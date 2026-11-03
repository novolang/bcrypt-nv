# Changelog

All notable changes to bcrypt-nv are recorded here. The format is
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this
package follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html)
with the pre-1.0 rule that a breaking change bumps the MINOR number.

## 0.1.0 — 2026-11-03

### Changed

- The wire-format readers use `!` for error propagation, the variant, S-box and refusal dispatch are `match` expressions, the private searches (`first_zero`, `alphabet_index`, `first_outside`, `dollar_at`) answer an optional rather than `-1`, and the dollar sign is a character literal; no public signature or behaviour changes.

This release requires novo 0.23.0 or later.

## [0.1.0] — 2026-10-10

**The bodies.**  The interface published as 0.0.1 is implemented: the
Eksblowfish key schedule over OpenBSD's own `blowfish.c`, the five
prefixes with what each one records, and bcrypt's base64 alphabet both
ways.

### Added

- `bcryptblowfish` — the 1042-word state as a `@value` struct, the
  round function and one block encryption, and the expensive schedule:
  `expand_key`, `expand_key_salted`, and the `eks_setup` that takes
  three already-checked values and cannot fail.
- `bcryptinput` — the 72-byte limit and the embedded NUL as checked
  refusals, with `password_truncating` as the one call that does what
  every other bcrypt does, under a name a reviewer sees.
- `bcryptcost`, `bcryptvariant`, `bcryptmcf`, `bcrypthash`,
  `bcrypterr` — the cost as a validated value, the five prefixes with
  `computes_alike` and `is_writable`, the sixty characters and bcrypt's
  own alphabet, hashing and verifying with a constant-time comparison,
  and seven refusals divided into input faults and format faults.
- `tests/bcrypt_edge_tests.nv` — every arm of the seven refusals
  through the four questions asked about one, all five prefixes
  round-tripped, the parse refusals field by field, all four S-boxes,
  the zero-salt corner, and the whole hash path at the minimum cost.
  The three suites beside it keep their assertions as published.
- Coverage is measured suite by suite with `novo test --cov
  --report=lcov` and merged per line: 383 of 386 lines under `src/`.
  The three lines a correct run cannot reach carry `// cov: skip` with
  the reason beside them.

### Changed

- `bcryptmcf.parse` answers a cost field outside bcrypt's range as
  `BcryptMalformed` at that field, through a new private
  `cost_refusal`, so that the promise its doc comment makes — every
  refusal names the field it stopped in and the offset it stopped at —
  holds for every input.  `bcryptcost.cost_of_text` still answers
  `BcryptCostOutOfRange` to a caller who chose the number itself.

### Changed

- **One fixture in `tests/bcrypt_cover_tests.nv` is corrected, and that
  is the one edit to the oracle.**  The case named "and the salted form
  gives a different schedule again", at line 87, built its salt with
  `bytes.zeros(16)` — sixteen zero bytes — and then asserted that the
  salted schedule differs from the unsalted one.  It cannot: OpenBSD's
  `Blowfish_expandstate` XORs each salt word into the block it carries
  between encryptions (`datal ^= Blowfish_stream2word(data, databytes,
  &j)`), and an all-zero salt XORs nothing, so it computes exactly what
  `Blowfish_expand0state` computes.  Measured three ways: OpenBSD's own
  C, compiled and run with the key `"secret"`, answers P[0] =
  0xafd86852 = 2950195282 for both the zero-salt and the unsalted
  schedule and 0x01afeb8e = 28306318 for a salt whose first byte is 1;
  this port answers those same three values, and
  `tests/bcrypt_edge_tests.nv` pins all three.

  The case's name and its assertion agree — salting changes the
  schedule "again" — and only the fixture disagreed, so the fixture is
  the thing that was wrong: it now passes `bytes.from_str("saltysalt16byte")`,
  which is a salt, and the case asserts what it says.  Nothing else in
  any test file moved, and the three published `$2a$06$` vectors, which
  depend on the same schedule, were green throughout.

### Known

## 0.0.2 — 2026-10-25

A file that names a sibling module's type, function or constant now has the `use` line for that module (E2033, E2003).  No signature and no behaviour changed.

## [0.0.1] — 2026-09-17

**The interface, published before anyone implements it.** Every public
type and function carries its full signature, its effect row and its
doc comment; every body is `todo()`; the release is recorded
`implemented = false`.

### Added

- `bcryptinput` — the decision the package is built around. A
  password over 72 bytes and a password with a zero byte in it are
  REFUSALS, not truncations. Every other bcrypt in the world
  truncates silently, so two passwords sharing their first 72 bytes
  are one password there and nobody is told — which is how a password
  manager's hundred-character passphrase quietly becomes a
  seventy-two-character one. `password_truncating` is the classic
  behaviour, under a name a reviewer sees and a `grep` finds.
- `bcryptcost` — the cost as a checked value rather than an `Int`. A
  library's default work factor is a security decision nobody
  revisits; `BCRYPT_COST_DEFAULT` is a named constant a deployment can
  read and print, and `needs_rehash` is the question a login endpoint
  asks at the one moment a stored hash's cost can be raised.
- `bcryptblowfish` — Blowfish and the expensive key schedule, with the
  1042-word state as a `@value` struct, so a password check allocates
  nothing. `eks_setup` CANNOT FAIL: it takes three already-checked
  values, so by the time the schedule runs there is nothing left to
  check and there is no error channel for a reader to wonder about.
- `bcryptvariant` — the five prefixes as an enum with no arm meaning
  "whatever the string said", `computes_alike` so that a database of
  `$2a$` rows is verifiable without five code paths, and
  `is_writable`, which is true for `Bcrypt2b` alone.
- `bcryptmcf` — the sixty characters both ways, and bcrypt's own
  base64 alphabet as a published constant, because the alphabet is the
  single thing a from-scratch bcrypt gets wrong and a hash encoded
  with RFC 4648's is sixty plausible characters that verify against
  nothing.
- `bcrypthash` — hashing and verifying. A wrong password is
  `Ok(false)` and a row that is not a bcrypt hash is `Err`, because a
  login endpoint that conflated them would report a database fault as
  a bad password.
- `bcrypterr` — seven refusals, with `is_input_fault` and
  `is_format_fault` dividing a bug in the calling code from a bad row
  in the database.

### Known

- `novo test` is red, and that is the release's expected state: every
  assertion in the three API suites reaches `not implemented:
  bcrypt-nv.<module>.<fn>`.
- **The salt is a parameter, and that is what makes this `core`.**
  Generating one costs `[rand]`, which this layer's budget does not
  admit. The by-product is that hashing is a pure function of its
  three inputs, so a test reproduces a published hash with no injected
  generator and the one line of a program that reads a random source
  is visible. No effect row in this package wanted to widen.
- **`BcryptCost`, `BcryptPassword`, `BcryptSalt` and `BcryptHash` are
  plain structs and not `@value` ones.** Each is a `Result` payload,
  and a `@value` struct may not be one (E2015). `BcryptState` and
  `BcryptBlock`, which are never in a `Result`, are `@value`.
- **No device claim, and no probe.** The arithmetic is device-shaped;
  the 4 KiB of Blowfish tables that every step of the schedule copies
  is not. The README says so and points a firmware author at pbkdf2-nv.
- **No dependency on crypto-nv.** bcrypt uses no hash function at all,
  so the only thing it would want is `digest.ct_eq`. Taking it would
  put SHA-2, SHA-1, MD5 and HMAC into the footprint of a caller who
  wanted a password hash and nothing else; `bcrypthash.verify` does
  the constant-time comparison itself and the README says where the
  registry's own lives.
- **Argon2, scrypt, the other `crypt(3)` formats and any password
  policy are named as missing**, not stubbed.
