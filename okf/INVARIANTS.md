---
title: "auto-okf invariants"
status: "normative"
keywords: "MUST and MUST NOT are RFC 2119 keywords."
---

# auto-okf invariants

These are the rules of auto-okf that the code and the tests rely on. Each
section keeps the number that the code cites, such as `§8`. A rule that
nothing cites is not here. The code is the detail of each rule.

## 0. Role and ground rules

auto-okf is a multi-writer store for bundles in the Open Knowledge Format
(OKF) on autobee. `@auto-okf/*` packages MUST NOT import from
`@autovault-ld/*`. okf holds its own copies of `keyspace.js`, `canonical.js`
and `revhash.js`.

## 1. Primary sources

`okf/store/package.json` pins autobee at exactly `2.12.1`, corestore at
`7.16.1` and hyperswarm at `4.17.0`. apply uses this hyperbee2 surface of the
view: `get`, `write()` batches with `tryPut`, `tryDelete` and `flush`, and
`createReadStream`.

## 2. Architecture: the log is the source of truth

The op log on autobee, one core per writer, is the source of truth. The bundle
and the view are projections, and neither is authoritative. Bundle edits enter
the log as ops (§9), and a converged view can write the bundle again byte for
byte.

## 3. Op schema

hyperschema and hyperdispatch generate the codec, committed under `spec/`. The
wire contract is append-only: no command id and no field is ever reordered or
removed.

```
id  wire name          op               fields
 0  create-concept     CreateConcept    id?, path, type            no id: mint. id: adopt (§6)
 1  set-field          SetField         id, key, value             LWW array register (§5)
 2  add-tag            AddTag           id, value                  OR-set add on `tags` (§5)
 3  rem-tag            RemTag           id, value, tags[]          OR-set remove by cited tags (§5)
 4  set-body           SetBody          id, base?, text            immutable revision (§5)
 5  set-path           SetPath          id, path                   rename (§7)
 6  delete-concept     DeleteConcept    id                         tombstone (§8)
 7  undelete-concept   UndeleteConcept  id
 8  resolve-conflict   ResolveConflict  id, keep, supersede[], text?   (§5)
 9  add-writer         AddWriter        key, indexer, swarmKey?    governance (§8)
10  remove-writer      RemoveWriter     key
11  set-writer-policy  SetWriterPolicy  key, namespacePrefixes[], rateCeiling

Every op also carries `clock` and `at`.
```

- The seq of an op is the position of its node in its writer's core,
  `node.length - 1`: unforgeable, and the same on every peer.
- apply MUST take the seq from the position for every node, accepted or
  rejected, and records seq plus one in `seen/<writerKey>`.
- An empty block takes a position and never reaches apply, so seqs can have
  gaps.
- For a node without a positive integer `length`, apply throws and autobee
  closes.
- The tag (opId) is `writerKey || seq` in hex, the seq in minimal lowercase
  hex. apply derives it from the node, never from the payload.
- `clock` is the writer's vector clock: the op's own position, and the last
  folded position (`seen/` minus one) of each writer that §8 names.
- `at` is the writer's wall-clock milliseconds at append. It is never an input
  to merge, order or conflict detection, and is the sole source of the
  `log.md` date headings. A missing or garbage `at` is no rejection, and
  materializes as `1970-01-01`.
- Every string is NFC-normalized before keying, hashing or comparison.
- apply rejects an undecodable or oversize op into
  `flag/rejected/<writerKey>/<seq>`. apply MUST NOT throw.
- The limits, in fixed check order, with one recorded reason:

```
1  op     at most 64 KiB (65536 bytes)   before decode
2  path   at most 1024 bytes             after decode
3  path   at most 64 deep                after decode
```

## 4. View keyspace

Escaping is mandatory: no user string goes raw into a key.

```
c/<id>/meta                    { type, created: tag, deleted?: tag }
c/<id>/f/<key>                 field state: LWW array register, or OR-set element map
c/<id>/path                    current path { path, tag, ord }. ord is the global
                               apply ordinal (the count of nodes linearized so
                               far) at which the path was set
c/<id>/body                    head revision pointer (revHash)
c/<id>/rev/<revHash>           immutable revision { base, text, writer, at }
revbybase/<id>/<base>/<rev>    revisions by base, derived from c/<id>/rev/
path/<path>                    the id that holds the path
link/<from-id>/<to-path>       outbound links, extracted from the body (§9)
bl/<to-id>/<from-id>           backlinks, resolved links only
wanted/<path>/<from-id>        demand: one key per unresolved referrer. Not a flag
wantedrank/<inv-count>/<path>  rank of wanted paths, rewritten when a referrer
                               count changes. inv-count = MAX - count as a
                               16-digit zero-padded decimal, MAX = 10^16 - 1,
                               so an ascending scan gives the most wanted first
log/<ordinal>                  narration records for log.md (§9)
flag/<family>/...              conflict, clobber, staletag, pathcollision,
                               writeafterdelete, undelete, rejected, squat
seen/<writerKey>               last folded position + 1 (§3)
gov/writer/<key>               { indexer, namespacePrefixes, rateCeiling, swarmKey? }
gov/removed/<key>              revocation clock and seqAtRemoval (§8)
rate/<writerKey>               token-bucket state (§8)
```

The I2 view hash includes the bookkeeping families `seen/`, `rate/`,
`revbybase/` and `wantedrank/`, and materialize excludes them.

## 5. Merge semantics: fixed defaults

The rules are frozen.

- Only `tags` is an OR-set. Concurrent adds union, and an add wins over a
  concurrent remove that did not observe it.
- A `RemTag` cites every observed tag of the value, which the client computes.
  Citing an already-removed tag is a no-op, so concurrent removes never flag.
- Citing a never-observed tag has no effect, and apply records it once under
  `flag/staletag/<id>/<value>/<tag>`.
- Every other frontmatter key is an LWW array register under linearization
  order, and its value is a canonical array. An empty state materializes as
  the key omitted. A supersession by another writer with a different value
  writes `flag/clobber/<id>/<key>/<tag>`.
- apply rejects `reserved-key` a `SetField` whose `key`, after NFC, is exactly
  `tags`, `_id` or `_rev`. `_id` and `_rev` are never fields.
- materialize emits the first element of the `type` register as the scalar
  `type`. apply rejects `empty-type` a `SetField` on `type` with an empty
  array or a sole empty string. No accepted op makes `type` empty.

Every `SetBody` makes an immutable revision, keyed by its revHash:

```
revHash = SHA-256( len(base) || base || len(text) || utf8(NFC(text)) )

len()      an 8-byte big-endian length
base       the 64-character lowercase hex string
null base  encodes as len(0), eight zero bytes
```

- Two revisions on the same non-null base are siblings: apply keeps both,
  under exactly one `flag/conflict/<id>/<a>/<b>`.
- A `SetBody` with a null base cites the head, if one exists.
- A `SetBody` whose base is absent from `c/<id>/rev/` is stored and flagged
  `flag/conflict/<id>/<head>/<new>`, with `-` for no head. It never becomes
  head until a `ResolveConflict` selects it.
- apply rejects `bad-resolve` a `ResolveConflict` unless `keep` and every
  `supersede` entry exist under `c/<id>/rev/` and at least one cited flag is
  open. So the first valid resolve wins.
- A valid one makes `keep` the head and clears the cited `flag/conflict`
  entries, which nothing else clears. With `text`, apply synthesizes one
  revision with `base = keep` as the new head.

## 6. Identity: `_id` and `_rev`

`_id` is the stable identity of a concept, set exactly once. A tombstone keeps
it.

- A `CreateConcept` with no `id` mints: the `_id` is the tag of the creating
  op.
- A `CreateConcept` with an `id` adopts it. An adopted id MUST match
  `^[0-9a-f]{2,128}$` after NFC.
- apply rejects `duplicate-id` an adoption of an id that is already in `c/`.
  Creation never updates.
- For a mint whose tag is already in `c/`, apply mints the fallback id below
  instead, with the smallest `k >= 1` that gives an unseen id, and records the
  permanent `flag/squat/<squatted-id>/<tag>`.
- apply rejects `mint-collision-risk` an adopted id that equals a 64-hex
  writer key, or whose `writerKey` prefix is a current or former writer with
  `seq >=` the `seen/` value of that writer.
- apply policy-checks an op on an existing concept against the concept's
  current path, never an op-claimed path.
- `_rev` is the revHash of the body head at materialize. On ingest, the `base`
  of a `SetBody` is the `_rev` of the file.
- For a file without `_rev`, the `base` is the current head, or null if no
  revision exists.
- The frontmatter order is `_id`, `_rev`, `type`, then the other keys,
  canonically sorted.

```
fallback id = SHA-256( writerKey || seq || k ), as 64 hex

writerKey  the raw 32 bytes
seq, k     u64 LE
```

## 7. Paths, renames, collisions

`path` is an LWW register on the concept, not identity. A path is
NFC-normalized and stored without the `.md` suffix. Reservation and collision
checks compare casefolded, NFC-normalized components.

apply rejects `reserved-path` a path whose terminal component casefolds to
`index` or `log` or matches `\.conflict-[0-9a-f]{8,}$`. It rejects
`unsafe-path` a path that is absolute or escapes the bundle root.

- A rename and a concurrent edit merge: the edit targets the `_id`.
- Of two concurrent renames, the linearization winner holds, and apply records
  the loser in `flag/clobber/<id>/path/<tag>`.
- Of two concepts on one path, the first wins: the claim with the lower `ord`
  (§4) holds `path/<path>`.
- The loser is flagged `flag/pathcollision/<path>/<loser-id>` and materializes
  at `<path>.conflict-<first-8-hex-of-SHA-256(_id)>`. Two losers of one path
  that collide on 8 hex take the full 64 hex. materialize MUST NOT emit two
  concepts to one file.
- The flag clears when the claim of the loser stops colliding.
- apply detects casefold collisions on every peer and platform. The loser is
  flagged and materialized the same way, and keeps `path/<its exact path>`.
- Subtree moves do not exist in v1. A directory move is one `SetPath` per
  concept, with no atomicity.

## 8. Governance and the append-only guarantee

### Append-only

Append-only is a constant of the vault metadata. `init` writes it, open loads
it, and no op can represent it. The wire contract holds no op that destroys
bytes.

- `DeleteConcept` writes a tombstone. The concept leaves materialize,
  `index.md` and `path/`, and its bytes and `_id` remain.
- `UndeleteConcept` restores the concept and writes the audit record
  `flag/undelete/<id>/<tag>`.
- A write to a tombstoned concept lands, and apply flags it
  `flag/writeafterdelete`.

### Governance ops

`AddWriter`, `RemoveWriter` and `SetWriterPolicy` need an indexer issuer.
apply reads `gov/writer/<issuer>` at the linearized position of the op, and
rejects any other issuer `policy-governance`. apply also rejects these ops:

- A `RemoveWriter` that leaves zero indexers (`policy-governance`).
- An `AddWriter` with `indexer: false` that demotes the last live indexer
  (`policy-governance`).
- An `AddWriter` whose key is not 32 bytes (`bad-writer-key`).
- An `AddWriter` whose `swarmKey` is not 32 bytes (`bad-swarm-key`).

apply checks the length of a key only in an `AddWriter`. A `RemoveWriter`
whose key is not 32 bytes records `gov/removed/<key>`, and that record names
no writer. A `SetWriterPolicy` whose key is not 32 bytes, or whose key has no
`gov/writer/<key>` record, is rejected `policy-governance`.

A rejected governance op changes no `gov/` key. An accepted `AddWriter` stores
its `swarmKey` on `gov/writer/<key>`, and the swarm firewall of every peer
admits that key.

The key of the vault creator is the genesis indexer. apply seeds its record
with no `swarmKey`, and the invite binds the swarm key of the creator to
`genesisKey`. A folded `RemoveWriter` takes the swarm key of the removed
writer out of the allowlist of every peer.

### Revocation

Revocation is causal and in-band, never positional. For a `RemoveWriter`,
apply records in `gov/removed/<key>` the clock of the op and `seqAtRemoval`:
the entry of that clock for the removed writer, or -1 with no entry.

apply runs the revocation check only where `gov/removed/<key>` exists at the
linearized position of the op, so it binds only ops that sort after the
removal. It rejects two kinds of op from the removed writer `revoked`:

- An op with a seq above `seqAtRemoval`, whatever its clock claims.
- An op at `seq <= seqAtRemoval` whose clock does not strictly precede the
  revocation clock. The test compares every entry.

These rules support the check:

- apply rejects an op whose self entry in the clock does not equal its seq
  (`forged-clock`).
- The store puts into each clock the self entry, an entry for each writer with
  a `gov/writer` record, and no other key.
- apply never deletes a `gov/writer` record, so a revoked writer stays in the
  clock.
- apply never calls `host.removeWriter`, so each node of a revoked writer
  keeps linearizing on every peer.
- An accepted `AddWriter` that names a revoked writer deletes
  `gov/removed/<key>`.

**Revocation stops cooperating clients only. A revoked key with a modified
client can keep writing until the next generation. Quorum-signed revocation
epochs are the planned fix.**

### The grant, and admission before effect

apply MUST call `host.addWriter(key, { weight: 0 })` for every `AddWriter` op
that it folds, accepted or rejected, before every check that can reject the
op. A reorder can change the outcome of those checks. apply grants only a
32-byte key.

The grant makes the key an autobee writer, so its nodes reach apply.
Membership comes only from `gov/`: only an accepted `AddWriter` writes
`gov/writer/<key>`.

The ops of a writer take effect only after the `AddWriter` of an indexer
admits its key. Genesis alone needs no `AddWriter`. apply rejects each op of a
writer with no `gov/writer` record at the linearized position of the op:

- A content op is rejected `not-a-writer`. It takes no rate token and changes
  no `c/` key.
- A governance op is rejected `policy-governance`.

The store refuses an append until `db.writable` is true, that is until autobee
adds the writer. `db.writable` is not membership: a rejected `AddWriter` or a
forged approval makes a key writable, and apply then rejects each op of that
key.

### Order, rate limit and encryption

Every writer has weight 0, so autobee orders nodes by timestamp, then writer
key, then length. A writer stamps a node with its own wall clock, so a slow
clock loses each LWW race (§5). A peer does not process a node whose timestamp
is more than two hours past its own clock, and autobee bounds no timestamp in
the past. The op field `at` orders nothing.

The rate limit is a token bucket per writer:

- The ceiling is the `rateCeiling` of the `gov/writer` record, else
  `rate.defaultCeiling`, 1024 by default.
- A bucket starts full at admission, and the bucket of genesis at its first
  op.
- An accepted op of an indexer takes one token and adds one to every bucket,
  up to its ceiling.

okf supports `encryptionKey`, end to end.

## 9. Faces

### materialize

- `materialize(dir)` writes an OKF v0.1 bundle. Every byte is a function of
  the view (I9).
- Each live concept gives `<path>.md`: the frontmatter in the §6 order, then
  the head text and no other revision.
- Each directory gets a derived `index.md`, and the root a derived `log.md`,
  whose entries come from `log/`.
- A YAML scalar is double-quoted only if YAML otherwise reinterprets it. Lists
  are flow-style. Lines end in LF.
- Each write is atomic, with a containment check and a lock per path that
  ingest shares.

### The emission manifest

- The manifest is peer-local: the path and content hash of each file that
  materialize last wrote.
- materialize removes a file only if this run did not write it and its bytes
  match its entry.
- materialize never deletes or overwrites a `.md` file whose bytes differ from
  its entry, or that has no entry. It reports the file as pending-ingest.
- Ingest skips a file whose bytes match its entry.
- `materialize --force-mirror` restores unconditional mirroring.
- Exit codes: `0` for a clean run, `3` when only pending-ingest files remain,
  `1` for a failure, which includes an unsafe path. A stale file, a generated
  file that a person edited, is a notice.

### Ingest

Ingest turns the edits of a file into the smallest set of ops, never an op for
a whole file. It compares each frontmatter key except `_id` and `_rev` with
the view. The watcher reads a file only after its writes settle.

| Edit on disk | Ops |
|---|---|
| a changed key | `SetField`, `AddTag` or `RemTag` |
| a removed key | `SetField` with an empty array |
| a removed `tags` key | `RemTag` for every observed token |
| a changed body | one `SetBody` that cites the `_rev` of the file |
| a known `_id` at a new path | `SetPath` |
| no `_id` | a mint |
| an unknown `_id` | an adoption, under §6 |
| a deleted file | `DeleteConcept`, behind a confirmation guard |
| `index.md` or `log.md` | none |

- If two files hold one `_id`, the file at the view path of that `_id` is the
  original. Each other file is a copy: it gets a new concept, and the watcher
  emits `'copy'`.
- A vanished path MUST NOT emit `DeleteConcept` from the event that noticed
  it. The watcher deletes only when no ingest is pending or in flight.
  `scan()` ingests each file, and then deletes.

### Links

- apply, not ingest, extracts the links of each head text into `link/`, `bl/`
  and `wanted/`.
- A link whose target path holds no concept goes to `wanted/`, never to
  `flag/`. `wantedrank/` ranks `wanted/` by referrer count. The entry clears
  when a concept lands on the path.
- On every op that changes the path or liveness of a concept, apply resolves
  the affected edges again (I8). An edge to a vacated path moves from `bl/` to
  `wanted/`, and back when a concept occupies the path.

#### Extraction, normative

- Only CommonMark inline and reference links count. Autolinks and images do
  not.
- Extraction skips fenced code, indented code and inline code spans.
- A target with a URI scheme, or in protocol-relative form, is a citation, not
  a link.
- A target with a `/` prefix resolves from the bundle root. Any other target
  resolves from the directory of the source concept, with `.` and `..`
  normalized.
- A target that escapes the bundle root gives no link.
- Extraction strips the fragment and one trailing `.md`, and NFC-normalizes.
  The result keys `link/`.
- A `SetPath` resolves the relative links of its concept again.

### Ingest: preflight, pending files and scope

- Ingest refuses a file whose encoded `set-body` op exceeds `maxOpBytes` (§3),
  before it appends any op for that file.
- A pending file has no `_id` of its own: a note without `_id`, or a copy. Its
  ingest makes its concept, and the next materialize stamps its `_id`.
- `<bundle>/.okf-pending.json` records each pending file: its path, the sha256
  of its bytes, and the view path of its concept (`at`).
- A later ingest takes the recorded concept only if the file is at the
  recorded path, or if the same bytes are at another path and the recorded
  path is gone. The second case moves the concept.
- `scan()` tries the delete of each path that the manifest or the record lists
  and the disk no longer holds. The delete of a pending path deletes the
  recorded concept, behind the guard.

### Per-file state vocabulary (ADR-002)

`status` reports one state per file and changes nothing. The names are a
contract.

| State | Meaning |
|---|---|
| `in-log` | the bytes match the projection of the log |
| `pending-ingest` | not in the log, and ingest can make a concept |
| `dirty` | in the log, and the bytes differ |
| `absent` | in the log, missing from disk |
| `foreign` | not in the log or the manifest, and ingest cannot make a concept |

## 10. Generations: materialize, then import

- A generation is an act of the operator, never an op: `materialize`, then
  `auto-okf import`, which fills a new vault from the bundle with `_id`
  adoption.
- import reads the bundle once, writes nothing to it and opens no predecessor
  vault.
- A generation is the only way to reclaim bytes or to redact. The old vault
  stays on each replica until that replica is destroyed.
- Live state and identity cross (I11). Old revisions, attribution and clocks
  do not.
- For an encrypted vault, materialize says that the bundle is plaintext, and
  writes `.okf-encrypted` at its root before the first plaintext write.

### Rules of import

import refuses each of these before any write:

- A `<new-dir>` that is pinned, not empty, or not a directory.
- A `.conflict-<hex>` note.
- A note at or under a name that starts with `.okf-`, casefolded.
- A note with no `_id` (`IMPORT_MISSING_ID`).
- An entry that is not a regular file or a directory.
- A bundle with `.okf-encrypted`, without `--encryption-key`
  (`IMPORT_ENCRYPTION_KEY_REQUIRED`).

During and after the import:

- import first creates the claim file `okf-import-claim` in `<new-dir>` with
  an exclusive open. A second import refuses with `IMPORT_DIR_CLAIMED` and
  removes nothing.
- Import-mode ingest reads every `.md` file, dot segments included, except
  `index.md` and `log.md`. It ignores the manifest and `.okf-pending.json`,
  and treats every `_rev` as absent (`base: null`).
- The notes that a materialize of the new vault writes must equal the notes of
  the bundle, byte for byte, without the `_rev` lines. A difference fails with
  `IMPORT_FIDELITY`, and the error lists each one.
- On a failure, import removes what it created. A `<new-dir>` that existed
  stays, empty.

The new vault:

- A writer keypair MUST NOT recur across generations. The store derives the
  writer cores under the namespace `generation`: `'root'`, or
  `sha256(predecessorKey bytes)`.
- `--predecessor` records `predecessorKey`, unsigned and never verified.
  Consumers MUST treat cross-generation identity as trusted-operator scope. A
  joiner needs the new `okf-vault.json` to derive the namespace.
- `--metadata` carries `limits`, `rate` and `schemaVersion`, never the `swarm`
  allowlist. The invite lists only the swarm key of the peer that ran the
  import, and an indexer admits each writer again.

### What the bundle cannot hold

- The bundle omits a scalar `null`, writes only the first `type` value, and
  writes a reference or an object as a string.
- Two paths that fold together (NFC, then lowercase) are one path on a
  case-insensitive file system.
- materialize reads back each note and lists each difference from the view in
  `report.lossy`, as `{ id, path, key, before, after }`.
- `auto-okf materialize` warns for each entry and exits `1`. The operator
  fixes each value in the vault before the import.

## 11. Invariants

Each invariant has at least one test.

- I1: apply is a pure function of the linearized op sequence. It reads no
  clock, no randomness and no peer-local state.
- I2: peers that exchanged all ops have bit-identical views, by a hash of the
  full range scan.
- I3: a rebuild from scratch equals the incremental view.
- I4: the effect of no op disappears without a flag. A `wanted/` entry is
  demand, not loss.
- I5: after a concurrent add and a remove that did not observe it, the tag is
  present.
- I6: the result of a register depends only on the linearized order.
- I7: siblings on one non-null base stay until `ResolveConflict`. A `wanted/`
  entry clears when a concept lands on its path. A `pathcollision` flag clears
  when the loser gets a free path.
- I8: `path/`, `link/`, `bl/`, `wanted/`, `wantedrank/` and `revbybase/`
  derive from `c/` alone at every quiescent point. The `path/` winner comes
  from the `ord` in `c/<id>/path`.
- I9: converged peers write byte-identical bundles.
- I10: an op that governance rejects never changes `c/`, and the partition
  into applied and rejected ops is replay-stable.
- I11: a generation keeps the `_id`, `type`, fields, tags, path and head body
  of every live concept, byte for byte, except what the bundle cannot hold
  (§10).

## 12. Non-goals (v1)

v1 has no merge policy per key, no atomic subtree move, no text CRDT for
bodies and no HTTP API.

## 13. Deliverables

The packages are `@auto-okf/core` (ops, apply, keyspace), `@auto-okf/store`
(the vault on autobee, metadata, governance, replication, backpressure),
`@auto-okf/faces` (materialize, ingest, import) and `@auto-okf/cli` (the
`auto-okf` command).

## 14. Acceptance

I1 to I11 each pass. A generation round-trips a bundle byte for byte, without
the `_rev` lines, `index.md` and `log.md`, which re-derive.
