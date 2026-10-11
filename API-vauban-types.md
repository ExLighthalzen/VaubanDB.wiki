# vauban-types

Crate `vauban-types`: SQL Server data types, in-memory values, `NULL` and collations.

The crate holds the data structures — [`SqlType`], [`Len`], [`TypeFamily`], [`TypeInfo`],
[`Value`] with its payload types, [`Collation`] — and the rules of the type system:
three-valued comparison, conversions ([`convert`]), arithmetic, literals, precedence and
display.

The modules are declared here so that each rule lives in its own file and this one
stays a table of contents.

## Contents

- [`vauban_types`](#module-vauban_types)
- [`arith`](#module-arith)
- [`arith::eval`](#module-aritheval)
- [`arith::op_type`](#module-arithop_type)
- [`calendar`](#module-calendar)
- [`code_page`](#module-code_page)
- [`collation`](#module-collation)
- [`collation::Collation`](#methods-of-collationcollation)
- [`compare`](#module-compare)
- [`convert`](#module-convert)
- [`display`](#module-display)
- [`literal`](#module-literal)
- [`precedence`](#module-precedence)
- [`sql_type`](#module-sql_type)
- [`sql_type::SqlType`](#methods-of-sql_typesqltype)
- [`value`](#module-value)

## Module `vauban_types`

**vauban_types**



### Module: calendar

Civil calendar: days since an epoch ↔ year, month, day.

Public module, imported as-is by `sysfn` rather than reimplemented there.

The calendar is the **proleptic Gregorian** one, the calendar of `date`, `datetime2` and
`datetimeoffset` over their whole range: a year is a leap year when it is divisible by 4
and not by 100, or when it is divisible by 400, with no Julian period and no missing days
in 1582.

Everything here is integer arithmetic: no date crate is allowed in this workspace, and
floating point would lose days on the far end of the range.

The conversions use the classical "shifted year" trick: counting from the 1st of March
puts the leap day at the end of the year, so a year is 365 or 366 consecutive days and a
400-year era is exactly 146 097 days. Days are then re-based on 0001-01-01, which is
306 days after 0000-03-01.



### Module: code_page

Code page of a collation: the single-byte encoding of non-Unicode character data.

`char` and `varchar` hold one byte per character, and that byte is read through the code
page the collation names: under `SQL_Latin1_General_CP1_CI_AS`, code page 1252, the byte
`0x80` is `€` and `0x9C` is `œ`, where a Latin-1 reading would give the C1 control
characters instead. [`encode`] goes from a character to its byte, [`decode`] the other
way; both answer `None` when the character is not part of the page. Every byte decodes:
the five bytes Windows-1252 leaves unassigned (`0x81`, `0x8D`, `0x8F`, `0x90`, `0x9D`)
stand for the C1 control characters of the same value (`CHAR(129)` is U+0081,
`ASCII(NCHAR(129))` is 129).

This is the crate-wide table: the sort weights of
[`Collation::compare`](crate::Collation::compare) are indexed by the byte [`encode`]
returns, and `sysfn` builds `CHAR` and `ASCII` on the two functions below.


## Module `arith`

### `arith::BinaryOp`

*Enum*

A binary operator of T-SQL, as the binder hands it to this crate.

`Concat` is the `+` of two character or binary operands: the same token as `Add`, but a
different operation, so the binder tells the two apart before calling in.

**Variants:**
- `Add` - `+` on numbers and dates.
- `Sub` - `-`.
- `Mul` - `*`.
- `Div` - `/`.
- `Mod` - `%`.
- `BitAnd` - `&`.
- `BitOr` - `|`.
- `BitXor` - `^`.
- `Concat` - `+` on strings and binaries.

**Traits:** Eq, Copy

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Hash**
  - `fn hash<__H>(self: &Self, state: & mut __H)`
- **PartialEq**
  - `fn eq(self: &Self, other: &BinaryOp) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> BinaryOp`


## Module `arith::eval`

### `arith::eval::eval_binary`

*Function*

The value of `a op b`, whose type is `out`.

## Preconditions

`a` and `b` are already of the common type of the operands (the caller runs
[`implicit_result_type`](crate::implicit_result_type) then
[`convert`](crate::convert)), and `out` is the [`TypeInfo`] that
[`binary_op_type`](crate::binary_op_type) returned for `op` on those two types. The
scale and the precision of an exact result, and the declared length of a
concatenation, are read off `out`; they are not recomputed here.

`NULL` wins over everything: if either operand is [`Value::Null`] the result is
[`Value::Null`], for the nine operators, [`BinaryOp::Concat`] included — `'a' + NULL`
is `NULL`, which is `CONCAT_NULL_YIELDS_NULL ON`, the only setting this engine
supports.

## Errors

- **8134**, `Division by zero.`, when the divisor of `/` or `%` is
  zero, `float` included: SQL Server raises the error instead of producing an IEEE
  infinity;
- **8115**, `Converting expression to data type int overflowed.`, when
  the result does not fit in `out` — the word is `expression`, not a type name,
  because what overflows is the result of a computation, and the number is 8115 for
  every type, `tinyint` included, where a `CAST` would raise 220 or 232;
- **50000**, an internal error, when the two operands are not of the same family or
  when `out` does not match them: the caller broke the precondition above.

## Examples

```
use vauban_types::{BinaryOp, SqlType, TypeInfo, Value, eval_binary};

let int = TypeInfo::new(SqlType::Int, false);
let quotient = eval_binary(BinaryOp::Div, &Value::I32(-7), &Value::I32(2), &int)?;
assert_eq!(quotient, Value::I32(-3)); // integral division, truncated towards zero
## `Ok::<(), vauban_errors::SqlError>(())`
```

```rust
fn eval_binary(op: crate::arith::BinaryOp, a: &crate::value::Value, b: &crate::value::Value, out: &crate::sql_type::TypeInfo) -> vauban_errors::SqlResult<crate::value::Value>
```


## Module `arith::op_type`

### `arith::op_type::binary_op_type`

*Function*

The type of the result of `op` applied to operands of types `a` and `b`.

The three families of operators answer to three different rules:

- **concatenation** ([`BinaryOp::Concat`], and [`BinaryOp::Add`] when both operands are
  character or binary — the parser writes one `+` for both, and this function accepts
  either spelling): the result is the strongest of the two character or binary types,
  variable as soon as one operand is variable and Unicode as soon as one operand is,
  and its declared length is the sum of the two, capped at 8000 characters (4000 for
  the `N` types); a `max` operand gives a `max` result;
- **arithmetic** (`+`, `-`, `*`, `/`, `%`): the common type of the two operands
  ([`implicit_result_type`]) decides the family, and an exact-numeric result then goes
  through the precision-and-scale table. Two integers give the stronger integer type
  (`int / int` is
  an `int`: the division is integral), `money` against an integer stays `money`,
  `money` against a `decimal` joins the table with `numeric(19, 4)` as its precision,
  and an approximate operand carries everything to `float` (or to `real` when both
  operands are `real`). Only `datetime` and `smalldatetime` accept `+` and `-` with a
  number;
- **bitwise** (`&`, `|`, `^`): one operand is an integer or a `bit` and the other an
  integer, a `bit`, a character or a binary type, and the result is the stronger of the
  two (`bit & bit` stays `bit`, `binary & int` is an `int`).

The result is nullable as soon as one operand is, and carries the collation of the
character operand — the left one when both are character types.

## Errors

- **206**, when `date`, `time`, `datetime2` or `datetimeoffset` meets a number: those
  four types convert to no number, and when two operands have no common type
  (`uniqueidentifier` with a number);
- **257**, when a `datetime` or a `smalldatetime` meets a number under `*` or `/`: the
  date is converted to the other operand rather than the other way round. Not under
  `%`, which raises 402 on the pair, and not for the four temporal types that convert
  to no number, which raise 206;
- **8117** and **402**, when the pair has no such operator: `bit * bit`,
  `bit + bit`, `date + date`, `float % float`, a bitwise operator on a `float` or a
  `decimal`, a concatenation of a character operand with a binary one. Which of the two
  numbers is raised is the subject of the note at the top of this module.

## Examples

```
use vauban_types::{BinaryOp, SqlType, TypeInfo, binary_op_type};

let int = TypeInfo::new(SqlType::Int, false);
let one_five = TypeInfo::new(SqlType::Numeric { precision: 2, scale: 1 }, false);
let sum = binary_op_type(BinaryOp::Add, &int, &one_five)?;
assert_eq!(sum.ty, SqlType::Numeric { precision: 12, scale: 1 });
## `Ok::<(), vauban_errors::SqlError>(())`
```

```rust
fn binary_op_type(op: crate::arith::BinaryOp, a: &crate::sql_type::TypeInfo, b: &crate::sql_type::TypeInfo) -> vauban_errors::SqlResult<crate::sql_type::TypeInfo>
```


## Module `calendar`

### `calendar::DAYS_1900`

*Constant*: `i32`

Days from 0001-01-01 to 1900-01-01, the epoch of SQL Server's `datetime`.

`Value::Date` counts days from 0001-01-01 while [`crate::DateTime`] counts them from
1900-01-01: `date_days == DAYS_1900 + datetime_days`.



### `calendar::civil_from_days`

*Function*

Splits a day count into a civil date `(year, month, day)` of the proleptic Gregorian
calendar.

`days` is counted from **0001-01-01, which is day 0**, the convention of
[`crate::Value::Date`]. The returned month and day are 1-based. Day counts outside
`0..=3_652_058` (that is, outside `0001-01-01..=9999-12-31`) are still converted — the
arithmetic is exact for the whole `i32` range — but they are not values SQL Server can
store; use [`is_valid_civil`] to reject them.

## Examples

```
use vauban_types::calendar::{civil_from_days, DAYS_1900};

assert_eq!(civil_from_days(0), (1, 1, 1));
assert_eq!(civil_from_days(DAYS_1900), (1900, 1, 1));
assert_eq!(civil_from_days(730_119), (2000, 1, 1));
```

```rust
fn civil_from_days(days: i32) -> (i32, u8, u8)
```



### `calendar::days_from_civil`

*Function*

Counts the days from 0001-01-01 to the civil date `(y, m, d)` of the proleptic
Gregorian calendar.

The inverse of [`civil_from_days`], with the same origin: **0001-01-01 is day 0**, the
convention of [`crate::Value::Date`]. `m` and `d` are 1-based. The result is only
meaningful for a date [`is_valid_civil`] accepts; a nonsensical day such as
`(2000, 2, 31)` is normalised into the following month instead of being rejected, since
the function returns a number and not a result.

```rust
fn days_from_civil(y: i32, m: u8, d: u8) -> i32
```



### `calendar::is_valid_civil`

*Function*

Tells whether `(y, m, d)` is a date a `date` can store: a real day of the proleptic
Gregorian calendar, between 0001-01-01 and 9999-12-31.

The bounds are those of `date`, `datetime2` and `datetimeoffset`; the narrower ranges of
`datetime` (from 1753-01-01) and `smalldatetime` (1900-01-01 to 2079-06-06) are checked by
the conversion to those types, not here.

```rust
fn is_valid_civil(y: i32, m: u8, d: u8) -> bool
```


## Module `code_page`

### `code_page::decode`

*Function*

The character `byte` stands for under `collation`. Every byte has one: the five bytes
code page 1252 leaves unassigned (`0x81`, `0x8D`, `0x8F`, `0x90` and `0x9D`) stand for
the C1 control character of the same value.

This is the primitive of `CHAR` and of the readings of non-Unicode
bytes as text. `collation` is not consulted yet, for the reason [`encode`] gives.

```
use vauban_types::{Collation, code_page};

let latin1 = Collation::DEFAULT;
assert_eq!(code_page::decode(0x41, &latin1), Some('A'));
assert_eq!(code_page::decode(0x80, &latin1), Some('€'));
assert_eq!(code_page::decode(0x9C, &latin1), Some('œ'));
assert_eq!(code_page::decode(0x81, &latin1), Some('\u{81}'));
```

```rust
fn decode(byte: u8, collation: &crate::Collation) -> Option<char>
```



### `code_page::encode`

*Function*

The code page byte of `c` under `collation`, or `None` when the code page has no byte
for that character — an ideograph, an emoji, or one of the C1 control characters
U+0080..=U+009F, which code page 1252 replaces by 27 characters of its own.

This is the primitive of `ASCII` and of the conversions of a character value to its
non-Unicode bytes.

## Collations

Every collation VaubanDB accepts today is a code page 1252 collation, so `collation`
is not consulted yet; the day a second page is accepted, this function is where it is
selected, and callers already pass the collation of their operand.

```
use vauban_types::{Collation, code_page};

let latin1 = Collation::DEFAULT;
assert_eq!(code_page::encode('A', &latin1), Some(0x41));
assert_eq!(code_page::encode('é', &latin1), Some(0xE9));
assert_eq!(code_page::encode('€', &latin1), Some(0x80));
assert_eq!(code_page::encode('日', &latin1), None);
```

```rust
fn encode(c: char, collation: &crate::Collation) -> Option<u8>
```


## Module `collation`

### `collation::Collation`

*Struct*

A SQL Server collation, decomposed as in the 5-byte TDS `Collation` rule
(`[MS-TDS]` 2.2.5.1.2): a 20-bit LCID, 8 bits of comparison flags, a 4-bit version and
a `SortId`. Encoding to and decoding from the wire belong to the `tds` module; name
parsing is [`Collation::parse`] and comparison rules live in `compare`.

**Fields:**
- `lcid: u32` - Windows locale identifier, 20 bits (e.g. `0x0409` for `en-US`).
- `flags: u8` - Comparison flags, 8 bits: ignore case, ignore accent, ignore kana, ignore width,
- `version: u8` - Collation version, 4 bits (`0` for the legacy `SQL_*` collations).
- `sort_id: u8` - `SortId` of the legacy `SQL_*` collations; `0` for Windows collations.

**Methods:**

- `fn like(self: &Self, s: &str, pattern: &str, escape: Option<char>) -> bool` - The `LIKE` predicate: does `pattern` match the whole of `s` under this collation?
- `fn pattern_position(self: &Self, s: &str, pattern: &str) -> Option<usize>` - The position `PATINDEX(pattern, s)` returns, **1-based**, or `None` where `PATINDEX`
- `fn sort_key(self: &Self, s: &str, out: & mut Vec<u8>)` - Appends to `out` the sort key of `s` under this collation: a byte string whose order
- `fn parse(name: &str) -> SqlResult<Self>` - Parses a collation name into its five wire bytes, or fails with error 448
- `fn compare(self: &Self, a: &str, b: &str) -> Ordering` - Orders two strings under this collation.
- `fn compare_char(self: &Self, a: char, b: char) -> Ordering` - Compares two characters under the same rules as [`Collation::compare`], without
- `fn find(self: &Self, haystack: &str, needle: &str, start: usize) -> Option<usize>` - Position of the first occurrence of `needle` in `haystack` under this collation,
- `fn name(self: &Self) -> String` - The name of the collation, as the server spells it in a message.

**Traits:** Eq, Copy

**Trait Implementations:**

- **PartialEq**
  - `fn eq(self: &Self, other: &Collation) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> Collation`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Hash**
  - `fn hash<__H>(self: &Self, state: & mut __H)`


## Methods of `collation::Collation`

### `collation::Collation::compare`

*Function*

Orders two strings under this collation.

The collation picks one of four families of rules from its five bytes:

- **`_BIN2`**: UTF-16 code units, in numeric order. The shorter operand is padded
  with spaces, so `'abc'` sorts after `'abc' + CHAR(9)`.
- **`_BIN`**: the first character as a UTF-16 code unit, then the rest of the string
  as little-endian UTF-16 bytes; trailing spaces are dropped and a string that is a
  prefix of the other one is the smaller one.
- **`SQL_Latin1_General_CP1_*`**: the sort table of code page 1252 (the order of
  `varchar` data under these collations).
- **`Latin1_General_*`** and **`Latin1_General_100_*`**: the Windows rules, one table
  per version.

The two table families compare level by level over the whole string: first the
**primary** weights (the letter), then, when the collation is accent-sensitive
(`_AS`), the **accent** weights, then, when it is case-, kana- or width-sensitive
(`_CS`, `_KS`, `_WS`), a **tertiary** weight that orders the case first, the width
second and the kana last. An insensitive axis drops out of the comparison:
`'a' = 'A'` under `_CI_AS` and not under `_CS_AS`, `'e' = 'é'` under `_CI_AI` and not
under `_CI_AS` (`tests/collation.rs`, `case_sensitivity_follows_the_flag` and
`accent_sensitivity_follows_the_flag`).

The shorter operand is padded with spaces at each of these levels, which is what
makes trailing spaces insignificant: `'abc' = 'abc   '`. The padding is not a
trimming: a character that sorts below the space, such as a tab under the code page
1252 table, makes `'abc' + CHAR(9)` sort before `'abc'`.

What sets the two table families apart:

- the code page 1252 table sorts upper case before lower case, the Windows tables
  lower case first (`'A' < 'a'` against `'a' < 'A'` under `_CS_AS`);
- a few letters expand to two: `Æ` to `AE` and `ß` to `ss` in both, `Œ` to `OE` and
  `Þ` to `TH` under the Windows rules. Under the code page 1252 table `Ç` takes the
  primary weight of `C`, and these letters stay apart from their expansion through a
  level of their own, compared after the accents and before the case, which an
  accent-insensitive collation keeps: `'Ç' <> 'C'` under
  `SQL_Latin1_General_CP1_CI_AI`;
- the Windows rules leave the hyphen, the apostrophe, the en and em dashes and the
  control characters out of the first three levels, and compare them last, by
  position: `'a-b'` sorts after `'ab'` and before `'ac'`. `NUL` is ignored there
  altogether.

A character outside code page 1252 sorts after the characters of the tables, by
code point. The full-width forms of ASCII and the katakana are the exception: they
take the weights of the ASCII character and of the hiragana, and differ from them at
the tertiary level (`tests/collation.rs`, `kana_and_width_sensitivity_follow_the_flags`).
The full-width hyphen and apostrophe follow theirs to the last level, where the width
tells them apart under `_WS` (`full_width_hyphen_and_apostrophe_are_weighed_last`).

## Limits

A `SQL_*` collation sorts non-Unicode data (`char`, `varchar`) with the table of its
code page and Unicode data (`nchar`, `nvarchar`) with the Windows rules, and `_BIN`
sorts `varchar` data by code page byte with space padding. [`SqlString`](crate::SqlString)
does not say which side a value is on, so this function applies the `varchar` order
under `SQL_*` and the `nvarchar` order under `_BIN`: `'à' < 'á'` holds here, which is
the `varchar` answer.

The placement of a character outside code page 1252 by code point is a
simplification: SQL Server files `Ā` (U+0100) with the `a` and this function after
`ÿ`.

```
use std::cmp::Ordering;
use vauban_types::Collation;

let latin1 = Collation::DEFAULT;
assert_eq!(latin1.compare("abc", "ABC   "), Ordering::Equal);
assert_eq!(latin1.compare("e", "é"), Ordering::Less);
assert_eq!(latin1.compare("é", "f"), Ordering::Less);

let cs = Collation::parse("Latin1_General_CS_AS").unwrap();
assert_eq!(cs.compare("a", "A"), Ordering::Less);
let ai = Collation::parse("Latin1_General_CI_AI").unwrap();
assert_eq!(ai.compare("e", "É"), Ordering::Equal);
let bin2 = Collation::parse("Latin1_General_BIN2").unwrap();
assert_eq!(bin2.compare("Z", "a"), Ordering::Less);
```

```rust
fn compare(self: &Self, a: &str, b: &str) -> Ordering
```



### `collation::Collation::compare_char`

*Function*

Compares two characters under the same rules as [`Collation::compare`], without
allocating.

This is the primitive `LIKE` (character classes and ranges) and the string
functions of `sysfn` build on; they do not reimplement the collation.

The only difference with `compare` on two one-character strings is the space:
`compare(" ", "\t")` pads the empty side and compares a space with a tab, while
`compare_char(' ', '\t')` compares the two characters as they are. Under the
default collation the space sorts after the control characters, so both answer
`Greater` there; under the Windows rules the comparison of a space with an empty
string differs. Trailing-blank padding is a property of string operands, not of
characters.

```
use std::cmp::Ordering;
use vauban_types::Collation;

let latin1 = Collation::DEFAULT;
assert_eq!(latin1.compare_char('a', 'A'), Ordering::Equal);
assert_eq!(latin1.compare_char('e', 'é'), Ordering::Less);
let cs = Collation::parse("SQL_Latin1_General_CP1_CS_AS").unwrap();
assert_eq!(cs.compare_char('A', 'a'), Ordering::Less);
```

```rust
fn compare_char(self: &Self, a: char, b: char) -> Ordering
```



### `collation::Collation::like`

*Function*

The `LIKE` predicate: does `pattern` match the whole of `s` under this collation?

The wildcards are `%` (zero or more characters), `_` (exactly one character),
`[abc]` (one character of the set), `[a-c]` (one character of the range, bounds
included, in the order of the collation) and `[^abc]` / `[^a-c]` (the negation of
either). Any other character stands for itself and is compared with
[`Collation::compare_char`]: `'ABC' LIKE 'a%'` is true under `_CI`, `'é' LIKE 'e'`
is false under `_AS`.

`escape` is the character of the `ESCAPE` clause. It makes the character that
follows it literal — `%`, `_`, `[` or the escape character itself — and it does so
**inside a `[...]` set as well**. An escaped character is a member of the set and
nothing else: an escaped `]` does not close it, an escaped `^` right after the `[`
does not negate it, and an escaped `-` does not make a range, but an escaped
character may be the *bound* of a range. With `ESCAPE '!'` (each line is one
`SELECT CASE WHEN v LIKE p ESCAPE '!' THEN 1 ELSE 0 END`; `tests/like_escape_corpus.rs`):

| pattern | matches | does not match | why |
|---|---|---|---|
| `a[!]c` | nothing | `a!c`, `a]c` | the `]` is escaped, the `[` is never closed |
| `a[!]]c` | `a]c` | `a!c` | the set is `{]}` |
| `[^!]]` | `a`, `!` | `]` | negated `{]}`: the `^` still negates, the `]` is a member |
| `[!^a]` | `^`, `a` | `b` | escaped, the `^` is a member and negates nothing |
| `a[b!-d]c` | `abc`, `a-c` | `acc` | escaped, the `-` is a member: no range |
| `[!a-c]`, `[a-!c]` | `a`, `b`, `c` | `-` | an escaped character is still a bound |
| `[!!]` | `!` | `]` | the escape character escapes itself |
| `[a!]` | nothing | `a`, `]`, `a]` | escaped `]`, so the set is never closed |

The escape character is recognised **by identity**, not through the collation:
`'a%' LIKE 'aX%' ESCAPE 'x'` is false and `'aX%' LIKE 'aX%' ESCAPE 'x'` is true,
under `_CI_AS`, `Latin1_General_CS_AS` and `Latin1_General_BIN2` alike — had the
`X` been read as the escape, the pattern would have been the literal `a%`, and the
two answers would be the other way round. Under `_CI_AS`, `'ax' LIKE 'aX%' ESCAPE
'x'` is true as well, because the `X` is an ordinary character that `x` matches
and the `%` is a wildcard; that one is **false** under `_CS_AS` and `_BIN2`, for
the case of the `x` and not for the escape. And the escape character keeps its
power when it is itself a metacharacter of the pattern: with `ESCAPE '^'`, `[^a]`
is the set `{a}` and not a negation; with `ESCAPE '['`, `[[]` is the two literals
`[` and `]`, so `'[]'` matches it and `'['` does not; with `ESCAPE '-'`, `[a-c]`
is the set `{a, c}`.

A pattern that **ends with the escape character** matches nothing at all — inside a
set or outside it — and raises nothing: `'ab' LIKE 'ab!' ESCAPE '!'` and
`'ab!' LIKE 'ab!' ESCAPE '!'` are both false (the second one is the vector that
separates "matches nothing" from "the dangling escape is literal"). No error is
raised there.

**Trailing blanks.** The two sides are not treated alike, and not the way `=` treats
them either. Every character of the pattern is significant, blanks included, and
nothing pads the string to the length of the pattern: `'abc' LIKE 'abc '` is false
(where `'abc' = 'abc '` is true), and so is `'abc ' LIKE 'abc  '`. But the blanks
the pattern leaves over at the **end of the string** are forgiven: `'abc ' LIKE
'abc'` and `'abc  ' LIKE 'abc '` are true. They
are forgiven, not trimmed: the space of `'abc '` is still a character a `_` can
match, since `'abc ' LIKE 'abc_'` is true as well. Leading blanks are ordinary
characters (`' abc' LIKE 'abc'` is false).

`NULL` never reaches this function: three-valued logic belongs to the `binder` and
the `executor`.

Two edges the documentation does not cover:
* a `[` that no `]` ever closes is read in one of two ways, and which one depends on
  the collation ([`Collation::closes_class_at_pattern_end`]). Under the default
  collation the pattern matches **nothing**, the `[` not being a literal bracket:
  `'a[b' LIKE 'a[b'` is false, and so is `'ab' LIKE 'a[b'`. Under a Windows
  collation that is not binary, the end of the pattern closes the set instead, so
  `('ab' COLLATE Latin1_General_CI_AS) LIKE 'a[b'` is **true**. The documented way
  to match a bracket under either rule is `[[]`;
* the first unescaped `]` of a set closes it, so `[]]` is an empty set, which
  matches no character, followed by a literal `]`, and `'a]c' LIKE 'a[]]c'` is
  false.

```
use vauban_types::Collation;

let latin1 = Collation::DEFAULT;
assert!(latin1.like("abc", "a%", None));
assert!(latin1.like("ABC", "a_c", None));
assert!(!latin1.like("abc", "abc ", None));
assert!(latin1.like("abc ", "abc", None));
assert!(latin1.like("50%", "50!%", Some('!')));
```

```rust
fn like(self: &Self, s: &str, pattern: &str, escape: Option<char>) -> bool
```



### `collation::Collation::parse`

*Function*

Parses a collation name into its five wire bytes, or fails with error 448
(severity 16, state 1).

The name is matched case-insensitively (ASCII). `Latin1_General` and
`SQL_Latin1_General_CP1` are the known locales; anything else is error 448.

This is **not** a loose grammar: it accepts exactly the 72 names of the two
locales that `fn_helpcollations()` lists, and refuses the 1 656 other spellings of
the space made of the four heads below crossed with the seven suffix axes
(`tests::parse_accepts_exactly_the_names_the_server_has`).

What the 72 names are made of, head by head:

- `SQL_Latin1_General_CP1_` has **three** members and no more: `_CI_AI`, `_CI_AS`
  and `_CS_AS`, i.e. exactly the three that own a [`sql_sort_id`]. `_CS_AI` is
  missing, and so is every `_KS`, `_WS`, `_BIN`, `_BIN2`, `_SC` and `_UTF8`
  spelling of the legacy family;
- `Latin1_General_` has 18: `_BIN`, `_BIN2`, and `CI`/`CS` × `AI`/`AS` with an
  optional `_KS` and an optional `_WS`;
- `Latin1_General_100_` has 51: the same 16 sensitivity names, each with an
  optional `_SC` then an optional `_UTF8` after it, plus `_BIN`, `_BIN2` and
  `_BIN2_UTF8`;
- `Latin1_General_90_` has **none**: no `_90_` collation is installed, and every
  one of its 432 spellings answers 448.

Four rules summarise it, and the fourth carries its own exception: `CI`/`CS` and
`AI`/`AS` are required *together*; `_BIN` and `_BIN2` come *alone* instead; `_SC`
only exists on a `_100_` name; `_UTF8` only exists after `_SC`, except in
`Latin1_General_100_BIN2_UTF8`. The suffixes keep their order — `CI`/`CS`, `AI`/`AS`,
`KS`, `WS`, `BIN`/`BIN2`, `SC`, `UTF8` — and a head alone is not a name.

`_SC` (supplementary characters) has **no bit** in the 5-byte rule, so it is
checked and then dropped: `Latin1_General_100_CI_AS_SC` and
`Latin1_General_100_CI_AS` parse to the same five bytes. The name cannot be spelled
back in full: a deliberate difference from SQL Server.

The flags of a name decide how it compares: see [`Collation::compare`].

```
use vauban_types::Collation;

assert_eq!(
    Collation::parse("SQL_Latin1_General_CP1_CI_AS"),
    Ok(Collation::DEFAULT)
);
assert_eq!(Collation::parse("Klingon_CI_AS").unwrap_err().number, 448);
// A well-formed name the server does not have is refused just the same.
assert_eq!(
    Collation::parse("Latin1_General_CI_AS_SC").unwrap_err().number,
    448
);
assert!(Collation::parse("Latin1_General_100_CI_AS_SC").is_ok());
```

```rust
fn parse(name: &str) -> SqlResult<Self>
```



### `collation::Collation::sort_key`

*Function*

Appends to `out` the sort key of `s` under this collation: a byte string whose order
is the order of [`Collation::compare`], so that two strings are equal under it
exactly when their keys are equal (`tests/sort_key.rs`). The key carries its own
end, so that keys written end to end still order and group column after column
(`string_keys_order_as_compare_under_each_collation`).

Under a weight table the key holds, level after level, the weights
[`Collation::compare`] compares at that level: a level the collation ignores (the
case under `_CI`, the accents under `_AI`) leaves nothing, and the weights of the
trailing spaces a level pads with are left out, so `'abc'` and `'ABC  '` share a
key under `_CI`. Under `_BIN2` the key is the UTF-16 code units, trailing spaces
left out; under `_BIN`, the first code unit then the bytes of the others.

```
use vauban_types::Collation;

let key = |collation: &Collation, s: &str| {
    let mut out = Vec::new();
    collation.sort_key(s, &mut out);
    out
};
let latin1 = Collation::DEFAULT;
assert_eq!(key(&latin1, "abc"), key(&latin1, "ABC  "));
assert!(key(&latin1, "e") < key(&latin1, "é"));
let cs = Collation::parse("Latin1_General_CS_AS").unwrap();
assert_ne!(key(&cs, "abc"), key(&cs, "ABC"));
let windows = Collation::parse("Latin1_General_CI_AS").unwrap();
assert_eq!(key(&windows, "ae"), key(&windows, "Æ"));
```

```rust
fn sort_key(self: &Self, s: &str, out: & mut Vec<u8>)
```


## Module `compare`

### `compare::compare`

*Function*

Compares two values the way SQL Server does, with three-valued logic.

Returns:
- `Ok(None)` if `a` or `b` is [`Value::Null`], whatever the other operand is (`NULL`
  compared to anything is `UNKNOWN`);
- `Ok(Some(ordering))` if both values belong to the same family (table below);
- `Err` (an [`InternalError::Bug`] converted to a `SqlError` number `50000`) if the two
  values belong to different families. This is a broken precondition, not a SQL error:
  the caller must have converted both sides to a common type beforehand
  (`implicit_result_type` and `convert`). `None` is reserved to `NULL` and
  never signals an incompatibility.

## Families

| Family | Variants | Rule |
|---|---|---|
| boolean | `Bit` | `false < true` |
| integers | `I8`, `I16`, `I32`, `I64` | widened to `i64`, so `I8(255) > I16(3)` |
| decimals | `Decimal` | numeric value, whatever the precision and scale |
| money | `Money` | the `i64` amount in ten-thousandths |
| floats | `F32`, `F64` | widened to `f64` |
| strings | `String` | [`Collation::compare`] |
| bytes | `Bytes` | byte by byte, the shorter padded with `0x00` (`0x01 = 0x0100`) |
| guid | `Guid` | the bytes in the order SQL Server compares them ([`GUID_ORDER`]) |
| date | `Date` | days |
| time | `Time` | ticks since midnight |
| datetime | `DateTime` | `(days, ticks_300th)` |
| datetime2 | `DateTime2` | `(date, time)` |
| datetimeoffset | `DateTimeOffset` | the `utc` instant only; the offset is ignored |

Every other pair (`I32` against `Decimal`, `String` against `Bytes`, `DateTime`
against `DateTime2`, ...) is an error. `collation` is ignored for non-string values.

## Strings

Two strings are handed to [`Collation::compare`], which holds the whole rule: trailing
spaces ignored, primary weights of code page 1252 first, secondary weights (the
accents) next, case never (`_CI`). Its documentation also states the two limits of
that rule: each collation is compared like the default one, and the order is the
`varchar` one even for `nvarchar` data.

## Guids

`uniqueidentifier` values are ordered by groups of the textual form, from the last
group to the first, and inside each group by the **stored** bytes read from the first
to the last, never by the numeric value of the group. [`GUID_ORDER`] is that reading
order (`guid_comparison_order` in `tests/convert_binary.rs`).

## A provisional rule

- `Bytes`: the `0x00` padding reproduces the documented behaviour of `binary`.

## Examples

```
use std::cmp::Ordering;
use vauban_types::{compare, Collation, SqlString, Value};

let text = |t: &str| Value::String(SqlString { text: t.to_owned() });

assert_eq!(compare(&Value::Null, &Value::I32(1), &Collation::DEFAULT), Ok(None));
assert_eq!(
    compare(&Value::I8(255), &Value::I64(3), &Collation::DEFAULT),
    Ok(Some(Ordering::Greater))
);
assert_eq!(
    compare(&text("abc  "), &text("ABC"), &Collation::DEFAULT),
    Ok(Some(Ordering::Equal))
);
assert!(compare(&Value::I32(1), &Value::F64(1.0), &Collation::DEFAULT).is_err());
```

```rust
fn compare(a: &crate::Value, b: &crate::Value, collation: &crate::Collation) -> vauban_errors::SqlResult<Option<std::cmp::Ordering>>
```



### `compare::hash_key`

*Function*

Feeds the sort key of `v` under `collation` ([`sort_key`]) to `state`, in one
[`Hasher::write`]: two values equal under [`compare`] feed the same bytes, so they hash
alike under any [`Hasher`].

```
use std::collections::hash_map::DefaultHasher;
use std::hash::Hasher;
use vauban_types::{hash_key, Collation, SqlString, Value};

let hash = |t: &str| {
    let mut state = DefaultHasher::new();
    let v = Value::String(SqlString { text: t.to_owned() });
    hash_key(&v, &Collation::parse("Latin1_General_CI_AS").unwrap(), &mut state).unwrap();
    state.finish()
};
assert_eq!(hash("Straße "), hash("STRASSE"));
assert_ne!(hash("Straße"), hash("Strasse-"));
```

```rust
fn hash_key<H>(v: &crate::Value, collation: &crate::Collation, state: & mut H) -> vauban_errors::SqlResult<()>
```



### `compare::sort_key`

*Function*

Appends to `out` the sort key of `v` under `collation`: a byte string whose order is
the order of [`compare`], so that two values of the same family are equal under
[`compare`] exactly when their keys are equal (`tests/sort_key.rs`).

The key starts with a byte that names the family of the value, so `NULL` (which has
the smallest key) and values of different families have distinct keys; within a
family, the key follows the rule of the table of [`compare`]:

- `I8`, `I16`, `I32` and `I64` holding one number share its key (`I8(5)` and `I64(5)`,
  `value_keys_fold_the_differences_compare_ignores`);
- a decimal is keyed on its numeric value, its precision and scale left out (`1.5`
  and `1.500` share a key);
- `F32` is widened to `f64`, and `-0.0` has the key of `0.0`;
- a string is keyed by [`Collation::sort_key`], trailing spaces and the differences
  the collation ignores included;
- bytes are keyed without their trailing `0x00`, as the padding of [`compare`] has it;
- a `datetimeoffset` is keyed on its UTC instant.

Each key carries its own end, so the concatenation of the keys of the columns of two
rows orders and groups the rows column after column.

The collation is read for strings and ignored otherwise. A decimal whose scale is
beyond 38 has no key: the error is the one [`compare`] reports for it
(`a_decimal_scale_beyond_38_has_no_key`).

```
use vauban_types::{sort_key, Collation, Decimal, SqlString, Value};

let key = |v: &Value| {
    let mut out = Vec::new();
    sort_key(v, &Collation::DEFAULT, &mut out).unwrap();
    out
};
let text = |t: &str| Value::String(SqlString { text: t.to_owned() });
let decimal = |mantissa, scale| Value::Decimal(Decimal { mantissa, precision: 10, scale });

assert_eq!(key(&text("abc  ")), key(&text("ABC")));
assert!(key(&text("abc")) < key(&text("abd")));
assert_eq!(key(&decimal(15, 1)), key(&decimal(1500, 3)));
assert_eq!(key(&Value::F64(-0.0)), key(&Value::F64(0.0)));
assert_eq!(key(&Value::Bytes(vec![1])), key(&Value::Bytes(vec![1, 0, 0])));
```

```rust
fn sort_key(v: &crate::Value, collation: &crate::Collation, out: & mut Vec<u8>) -> vauban_errors::SqlResult<()>
```


## Module `convert`

### `convert::convert`

*Function*

Converts `v`, read as type `from`, to type `to`, under the optional `CONVERT` style.

`NULL` converts to `NULL` whatever the target: the nullability of `to` is the caller's
business (a `NOT NULL` column rejects the value at insert time, not here).

The source type is a parameter because it is not deducible from the value:
[`Value::String`] does not say whether it came from `varchar` or `nvarchar` (error 245
names one or the other), [`Value::DateTime`] serves both `datetime` and
`smalldatetime`, [`Value::Bytes`] both `binary` and `varbinary`, and the collation of a
string-to-string result is the collation of the source.

`style` is the third argument of `CONVERT`; `CAST` passes `None`. A style that means
nothing for the pair of types raises error 9809.

```rust
fn convert(v: &crate::Value, from: &crate::TypeInfo, to: &crate::TypeInfo, style: Option<i32>) -> vauban_errors::SqlResult<crate::Value>
```


## Module `display`

### `display::default_display`

*Function*

Renders `v`, whose type is `ty`, the way `CONVERT(varchar(40), v)` renders it.

This is the default (style 0) rendering, and the only one this crate offers: the styles of
`CONVERT` belong to the conversion itself (`convert::to_character` for `float` and
`money`, `convert::datetime` for dates, `convert::binary` for binaries).

## What `ty` decides

The variant of `v` fixes the shape of the result; `ty` supplies the declared parameters
the value does not carry: the scale of a `decimal`, the fractional digits of a `time`, the
length a `char` is padded to, the length a `binary` is padded to.

When the scale of a [`crate::Decimal`] differs from the scale `ty` declares, the mantissa
is **rescaled to the scale of `ty`**, rounding half away from zero — the rounding of SQL
Server, never truncation and never Rust's round-half-to-even.

## Two deliberate departures from `CONVERT`

* `Value::Null` renders as the four letters `NULL`. SQL Server never renders `NULL` as
  text — `CONVERT(varchar, NULL)` is `NULL` — but this function also composes error
  messages, where a `String` is the only possible answer. A caller that produces a SQL
  value (`convert`) handles `Value::Null` before calling in.
* A binary value renders as `0x` followed by upper-case hexadecimal, which is `CONVERT`
  **style 1**, not style 0: `CONVERT(varchar(40), 0x4E616D65)` without style yields the
  bytes read as characters (`Name`). The hexadecimal form is the one error messages, tests
  and clients need; the real binary-to-character conversion is `convert::to_character`'s.

## Broken preconditions

The function returns a `String`, never an error, and never aborts in a release build. When
the variant of `v` does not match `ty.ty` — a [`Value::I32`] with a `varchar` type, say —
it renders the natural form of `v` (what its own family imposes) and trips a
`debug_assert!`: that mismatch is a bug of the caller, and raising a second error while
building the text of a first one would be worse than a slightly odd string.

```rust
fn default_display(v: &crate::Value, ty: &crate::TypeInfo) -> String
```


## Module `literal`

### `literal::LiteralKind`

*Enum*

The kind of literal the lexer read, as the binder hands it over.

The kind is **given**, never guessed from the text: the lexer already decided it from
the delimiters (`N'…'`, `0x…`, `$…`) and from the shape of the number, and the same
characters can belong to two kinds (`15` is an `Integer`, `1.5` a `Decimal`, `$1.5` a
`Money`). See [`parse_literal`] for the exact payload each kind expects.

**Variants:**
- `Integer` - A whole number written without an exponent: `parser::Literal::Integer`.
- `Decimal` - A fixed-point number: `parser::Literal::Decimal`.
- `Float` - A number written with an exponent: `parser::Literal::Float`.
- `Money` - A `$`-prefixed amount: `parser::Literal::Money`.
- `Hex` - A `0x`-prefixed binary string: `parser::Literal::Binary`.
- `Str` - A character string written `'…'`: `parser::Literal::Str { unicode: false }`.
- `NStr` - A character string written `N'…'`: `parser::Literal::Str { unicode: true }`.

**Traits:** Eq, Copy

**Trait Implementations:**

- **Hash**
  - `fn hash<__H>(self: &Self, state: & mut __H)`
- **PartialEq**
  - `fn eq(self: &Self, other: &LiteralKind) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> LiteralKind`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `literal::parse_literal`

*Function*

Gives a T-SQL literal its value and its type.

`text` is the **payload the parser stored in its AST**, never the source text between
delimiters. The parser produces exactly these forms (this module is the reference in
case of disagreement):

| [`LiteralKind`] | content of `text` | examples |
|---|---|---|
| [`Integer`](LiteralKind::Integer) | decimal digits, no sign | `"0"`, `"2147483648"` |
| [`Decimal`](LiteralKind::Decimal) | digits and one point, no sign | `"1.50"`, `".5"`, `"1."` |
| [`Float`](LiteralKind::Float) | mantissa, `e`/`E`, signed exponent | `"1e3"`, `"1.5E-2"` |
| [`Money`](LiteralKind::Money) | the amount **without** the `$`, sign kept | `"1.5"`, `"-1.50"` |
| [`Hex`](LiteralKind::Hex) | hexadecimal digits **without** the `0x` | `"1F"`, `""` |
| [`Str`](LiteralKind::Str) | the text, already unescaped, no quotes | `"a'b"`, `""` |
| [`NStr`](LiteralKind::NStr) | idem, for `N'…'` | `"x"` |

The typing rules:

- `Integer` is `int` while the value fits, then `numeric(p, 0)` where `p` counts the
  digits **after leading zeros are dropped**: `2147483648` is `numeric(10,0)` and
  `00000000002147483648` is `numeric(10,0)` too. No literal is a `bigint`;
- `Decimal` is `numeric(p, s)` where `s` counts the digits written after the point and
  `p` is `s` plus the digits of the integer part **after leading zeros are dropped**,
  at least 1: `1.50` and `01.50` are `numeric(3,2)`, `.5` is `numeric(1,1)`, `1.` is
  `numeric(1,0)` and `0.000` is `numeric(3,3)` — **not** `numeric(4,3)`, the leading
  zero of the integer part is not counted;
- `Float` is `float`, read by [`str::parse::<f64>`](str::parse);
- `Money` is `money`, rounded half away from zero to four decimals;
- `Hex` is `varbinary(n)` with `n` the number of bytes; `0x` alone is an empty
  `varbinary(1)`;
- `Str` is `varchar(n)` and `NStr` is `nvarchar(n)`, `n` counting **characters**, at
  least 1: `''` is `varchar(1)`. Past 8 000 characters (4 000 for `nvarchar`) the type
  is `varchar(max)` / `nvarchar(max)`.

The returned [`TypeInfo`] is never nullable — a literal is never `NULL`, and `NULL` and
`DEFAULT` are not kinds of this function, the binder types them — and carries
[`Collation::DEFAULT`](crate::Collation::DEFAULT) for `Str` and `NStr`.

## Errors

A `text` that does not match its `kind` is an internal error: the lexer cannot produce
it, so it means the caller built the payload by hand.

Three user errors, one per shape of number:

- more than 38 digits, integer or fixed-point: error 1007, severity 15, state 1, which
  quotes the number; there is **no** fallback on `float`;
- a `float` literal out of the range of a double: error 168, severity 15, state 1,
  which quotes the literal;
- a `money` literal out of the range of `money`: error 151, severity 15, state 1, where
  the literal is quoted **with** its `$`.

## Examples

```
use vauban_types::{LiteralKind, SqlType, Value, parse_literal};

let (value, ty) = parse_literal(LiteralKind::Integer, "1")?;
assert_eq!(value, Value::I32(1));
assert_eq!(ty.ty, SqlType::Int);
assert!(!ty.nullable);
## `Ok::<(), vauban_errors::SqlError>(())`
```

```rust
fn parse_literal(kind: LiteralKind, text: &str) -> vauban_errors::SqlResult<(crate::Value, crate::TypeInfo)>
```


## Module `precedence`

### `precedence::CollationLabel`

*Enum*

Where the collation of a character expression comes from, which decides which side wins
when an operator meets two of them.

The three labels rank, strongest first:

- [`CollationLabel::Explicit`]: the expression carries a `COLLATE` clause;
- [`CollationLabel::Implicit`]: the expression reads a column, whose collation is the
  one its declaration gave it;
- [`CollationLabel::CoercibleDefault`]: a literal, a variable, a parameter or the
  conversion of a value that is not a string, which takes the default collation and
  gives way to anything stronger.

The fourth label of the rules, the *no-collation* of two implicit collations that
differ, is not a variant: [`collation_of_result`] answers it with error 457 as soon as
it appears.

**Variants:**
- `Explicit(crate::collation::Collation)` - A `COLLATE` clause.
- `Implicit(crate::collation::Collation)` - The collation of a column.
- `CoercibleDefault(crate::collation::Collation)` - The default collation, which any other label overrides.

**Methods:**

- `fn collation(self: &Self) -> Collation` - The collation the label carries.
- `fn strength(self: &Self) -> u8` - 2 for an explicit collation, 1 for an implicit one, 0 for the default: the stronger

**Traits:** Eq, Copy

**Trait Implementations:**

- **PartialEq**
  - `fn eq(self: &Self, other: &CollationLabel) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> CollationLabel`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Hash**
  - `fn hash<__H>(self: &Self, state: & mut __H)`



### `precedence::collation_of_comparison`

*Function*

The collation two strings are compared under, by a comparison, `LIKE`, `IN` or a
function that searches one string in another (`CHARINDEX`, `REPLACE`).

The stronger label wins; two labels of the same strength must carry the same
collation, except two defaults, where the left one is kept. `cs = 'A'` compares under
the collation of the column `cs`, `cs = ci COLLATE Latin1_General_CI_AS` under the
explicit one (`tests::an_explicit_collation_wins_over_a_column`).

## Errors

Error 468, naming `operation`, when the two labels are both explicit or both implicit
and their collations differ: `SELECT 1 FROM dbo.t WHERE cs = ci;` over a
`Latin1_General_CS_AS` column and a `Latin1_General_CI_AS` one.

```rust
fn collation_of_comparison(left: CollationLabel, right: CollationLabel, operation: &str) -> vauban_errors::SqlResult<CollationLabel>
```



### `precedence::collation_of_result`

*Function*

The collation of the result of an operator that returns one of its string operands: a
concatenation, a `CASE`, `COALESCE`, `IIF`.

The rule of [`collation_of_comparison`], except for two implicit collations that differ:
the result has no collation at all, which SQL Server refuses at once, whatever then
reads the value (`tests::two_columns_leave_a_concatenation_without_collation`).

## Errors

- error 468, naming `operator`, for two explicit collations that differ:
  `SELECT 'a' COLLATE Latin1_General_CI_AS + 'b' COLLATE Latin1_General_CS_AS;`;
- error 457, naming `operator` and the type `ty` of the result, for two implicit
  collations that differ: `SELECT cs + ci FROM dbo.t;`.

```rust
fn collation_of_result(left: CollationLabel, right: CollationLabel, operator: &str, ty: &crate::sql_type::SqlType) -> vauban_errors::SqlResult<CollationLabel>
```



### `precedence::implicit_result_type`

*Function*

The common type of two operands: the type both convert to implicitly before an operator
or a comparison combines them.

The type is the one of higher precedence, widened so that it holds both operands:

- two `decimal` or `numeric` operands, or one of them and any other exact number, give
  `s = max(s1, s2)` and `p = min(38, max(p1 - s1, p2 - s2) + s)`, an operand that is not
  `decimal` counting with the precision and the scale of its own type (`int` is
  `numeric(10, 0)`); a pair whose spellings differ reads `numeric`;
- two character or two binary operands give the wider of the two declared lengths, `max`
  beating every fixed length;
- two `time`, `datetime2` or `datetimeoffset` operands give the wider scale;
- two identical types give that type.

The result is nullable as soon as one operand is, and carries the collation of the
character operand — the left one when both are character types.

This is **not** the type of the result of an operator: the common type of
`numeric(2, 1)` and `numeric(2, 1)` is `numeric(2, 1)`, while their quotient is
`numeric(8, 6)`. That table is `binary_op_type`'s.

## Errors

Error 206, `Type mismatch: <a> cannot be combined with <b>.`, when the two types have
no implicit conversion at all: `uniqueidentifier` with a number, a date or a binary, and
`date`, `time`, `datetime2` or `datetimeoffset` with a number or a binary.

A `uniqueidentifier` paired with a number is named first, on both written sides, in
four constructs: arithmetic, two-argument `COALESCE`, the branches of a `CASE` and the
`=` comparison. [`common_type_clash`] lists them, and lists too the `ISNULL` shape that
reads the same pair the other way round, which no caller reaches here because this
engine answers those shapes with a row instead of a 206.

The other pairs are named in the order the caller passed them, because there the
constructs disagree and this signature says nothing about which one is asking: `SELECT
COALESCE(1, CAST('20010102' AS date));` and `SELECT COALESCE(CAST('20010102' AS date),
1);` both name `int` before `date`, and the two branches of a `CASE` answer likewise,
whereas `SELECT CASE WHEN 1 = CAST('20010102' AS date) THEN 1 ELSE 0 END;` and its
reverse both name `date` first, as `SELECT 1 + CAST('20010102' AS date);` and its
reverse do. Caller order therefore serves one written order of each of those
constructs; the arithmetic order, which needs no such arbitration, belongs to
`arith::op_type` and its [`ordered_operand_type_clash`]. The `COALESCE` shapes caller
order reproduces, and the reversed ones it does not, are listed in the
`common_type_clash_keeps_caller_order` test of `tests/op_type.rs`.

```rust
fn implicit_result_type(a: &crate::sql_type::TypeInfo, b: &crate::sql_type::TypeInfo) -> vauban_errors::SqlResult<crate::sql_type::TypeInfo>
```


## Module `sql_type`

### `sql_type::Len`

*Enum*

Declared length of a character or binary type.

**Variants:**
- `Fixed(u16)` - SQL Server `(n)`: a fixed maximum, in characters or bytes.
- `Max` - SQL Server `(max)`: up to 2^31 - 1 bytes.

**Traits:** Eq, Copy

**Trait Implementations:**

- **PartialEq**
  - `fn eq(self: &Self, other: &Len) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> Len`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Hash**
  - `fn hash<__H>(self: &Self, state: & mut __H)`



### `sql_type::SqlType`

*Enum*

A SQL Server scalar data type, with its declared parameters.

`sql_variant` and `xml` are not represented yet (reserved for later versions).

**Variants:**
- `Bit` - SQL Server `bit`.
- `TinyInt` - SQL Server `tinyint` (unsigned, `0..=255`).
- `SmallInt` - SQL Server `smallint`.
- `Int` - SQL Server `int`.
- `BigInt` - SQL Server `bigint`.
- `Decimal{ precision: u8, scale: u8 }` - SQL Server `decimal(p, s)`.
- `Numeric{ precision: u8, scale: u8 }` - SQL Server `numeric(p, s)`.
- `Float` - SQL Server `float` (`float(53)`, 8 bytes).
- `Real` - SQL Server `real` (`float(24)`, 4 bytes).
- `Money` - SQL Server `money`.
- `SmallMoney` - SQL Server `smallmoney`.
- `Char(Len)` - SQL Server `char(n)`.
- `VarChar(Len)` - SQL Server `varchar(n)` / `varchar(max)`.
- `NChar(Len)` - SQL Server `nchar(n)`.
- `NVarChar(Len)` - SQL Server `nvarchar(n)` / `nvarchar(max)`.
- `Binary(Len)` - SQL Server `binary(n)`.
- `VarBinary(Len)` - SQL Server `varbinary(n)` / `varbinary(max)`.
- `Date` - SQL Server `date`.
- `Time(u8)` - SQL Server `time(s)`; the payload is the fractional-seconds scale, `0..=7`.
- `DateTime` - SQL Server `datetime`.
- `SmallDateTime` - SQL Server `smalldatetime`.
- `DateTime2(u8)` - SQL Server `datetime2(s)`; the payload is the fractional-seconds scale, `0..=7`.
- `DateTimeOffset(u8)` - SQL Server `datetimeoffset(s)`; the payload is the fractional-seconds scale, `0..=7`.
- `UniqueIdentifier` - SQL Server `uniqueidentifier`.

**Methods:**

- `fn is_string(self: &Self) -> bool` - Returns `true` for the character types that carry a collation: `char`, `varchar`,
- `fn is_exact_numeric(self: &Self) -> bool` - Returns `true` for the two types that carry a declared precision and a declared
- `fn name(self: &Self) -> &'static str` - The SQL name of the type, lower-cased and without its parameters, as SQL Server
- `fn error_name(self: &Self) -> &'static str` - The name SQL Server uses **inside its error messages**.
- `fn declaration(self: &Self) -> String` - The type with its parameters, spelled as in a `CREATE TABLE` or a `CAST`:
- `fn family(self: &Self) -> TypeFamily` - The [`TypeFamily`] this type belongs to.

**Traits:** Eq, Copy

**Trait Implementations:**

- **PartialEq**
  - `fn eq(self: &Self, other: &SqlType) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> SqlType`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Hash**
  - `fn hash<__H>(self: &Self, state: & mut __H)`



### `sql_type::TypeFamily`

*Enum*

The broad family a [`SqlType`] belongs to.

The families group the types that share one set of rules: conversion target, implicit
precedence, arithmetic. They follow the documented categories of the data types, with
two deliberate departures: `bit` is alone (it is neither an
integer for `CAST` nor a numeric for arithmetic), and every date or time type is in a
single `DateTime` family (they convert to one another under the same rules).

**Variants:**
- `Bit` - `bit`.
- `Integer` - `tinyint`, `smallint`, `int`, `bigint`.
- `ExactNumeric` - `decimal(p, s)` and `numeric(p, s)`.
- `ApproxNumeric` - `float` and `real`.
- `Money` - `money` and `smallmoney`.
- `Character` - `char`, `varchar`, `nchar`, `nvarchar`.
- `Binary` - `binary` and `varbinary`.
- `DateTime` - `date`, `time`, `datetime`, `smalldatetime`, `datetime2`, `datetimeoffset`.
- `Guid` - `uniqueidentifier`.

**Traits:** Eq, Copy

**Trait Implementations:**

- **Hash**
  - `fn hash<__H>(self: &Self, state: & mut __H)`
- **PartialEq**
  - `fn eq(self: &Self, other: &TypeFamily) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> TypeFamily`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `sql_type::TypeInfo`

*Struct*

What a column or an expression "is": a type, its nullability and, for character
types, its collation.

**Fields:**
- `ty: SqlType` - The scalar data type.
- `nullable: bool` - Whether the column or expression may hold `NULL`.
- `collation: Option<crate::collation::Collation>` - The collation, `Some` for character types only.

**Methods:**

- `fn new(ty: SqlType, nullable: bool) -> Self` - Builds a `TypeInfo` with the default collation when `ty` is a character type

**Traits:** Eq

**Trait Implementations:**

- **Hash**
  - `fn hash<__H>(self: &Self, state: & mut __H)`
- **Clone**
  - `fn clone(self: &Self) -> TypeInfo`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **PartialEq**
  - `fn eq(self: &Self, other: &TypeInfo) -> bool`


## Methods of `sql_type::SqlType`

### `sql_type::SqlType::declaration`

*Function*

The type with its parameters, spelled as in a `CREATE TABLE` or a `CAST`:
`int`, `decimal(5,2)`, `varchar(10)`, `varchar(max)`, `time(7)`, `datetime2(3)`.

No space follows the comma, which is the form SQL Server's own tools print. This
is a declaration, not a message: an error names a type by [`SqlType::error_name`].

```rust
fn declaration(self: &Self) -> String
```



### `sql_type::SqlType::error_name`

*Function*

The name SQL Server uses **inside its error messages**.

Identical to [`SqlType::name`] except for `decimal(p, s)`, which SQL Server names
`numeric` in messages 220, 232, 242, 245, 8114 and 8115: `CAST(1234 AS decimal(3,0))`
reports `Converting int to data type numeric overflowed.`

This is the only naming function `crate::errors` uses; everywhere else (catalogue,
`sys.types`, binder) [`SqlType::name`] is the source of truth.

```rust
fn error_name(self: &Self) -> &'static str
```



### `sql_type::SqlType::is_string`

*Function*

Returns `true` for the character types that carry a collation: `char`, `varchar`,
`nchar` and `nvarchar`. Binary types are not strings.

```rust
fn is_string(self: &Self) -> bool
```



### `sql_type::SqlType::name`

*Function*

The SQL name of the type, lower-cased and without its parameters, as SQL Server
writes it in `sys.types` and in the metadata a client reads.

Two distinct variants never share a name, so the name identifies the variant; the
parameters are added by [`SqlType::declaration`]. For the name SQL Server prints
*in an error message*, use [`SqlType::error_name`], which differs for `decimal`.

```rust
fn name(self: &Self) -> &'static str
```


## Module `value`

### `value::Date`

*Struct*

SQL Server `date`: days since 0001-01-01 in the proleptic Gregorian calendar
(2000-01-01 is day `730_119`).

**Fields:**
- `days: i32` - Days since 0001-01-01.

**Traits:** Eq, Copy

**Trait Implementations:**

- **PartialEq**
  - `fn eq(self: &Self, other: &Date) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> Date`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Hash**
  - `fn hash<__H>(self: &Self, state: & mut __H)`



### `value::DateTime`

*Struct*

SQL Server `datetime` (and `smalldatetime`, with whole minutes): days since
1900-01-01 and 1/300 s ticks since midnight, the storage layout of `datetime`.

**Fields:**
- `days: i32` - Days since 1900-01-01 (negative before).
- `ticks_300th: u32` - Ticks of 1/300 s since midnight.

**Traits:** Eq, Copy

**Trait Implementations:**

- **PartialEq**
  - `fn eq(self: &Self, other: &DateTime) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> DateTime`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Hash**
  - `fn hash<__H>(self: &Self, state: & mut __H)`



### `value::DateTime2`

*Struct*

SQL Server `datetime2(s)`: a [`Date`] and a [`Time`].

**Fields:**
- `date: Date` - The calendar date.
- `time: Time` - The time of day.

**Traits:** Eq, Copy

**Trait Implementations:**

- **Hash**
  - `fn hash<__H>(self: &Self, state: & mut __H)`
- **PartialEq**
  - `fn eq(self: &Self, other: &DateTime2) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> DateTime2`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



### `value::DateTimeOffset`

*Struct*

SQL Server `datetimeoffset(s)`: an instant in UTC plus the offset of the original
time zone.

**Fields:**
- `utc: DateTime2` - The instant, expressed in UTC.
- `offset_minutes: i16` - Offset from UTC in minutes, `-840..=840`.

**Traits:** Eq, Copy

**Trait Implementations:**

- **PartialEq**
  - `fn eq(self: &Self, other: &DateTimeOffset) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> DateTimeOffset`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Hash**
  - `fn hash<__H>(self: &Self, state: & mut __H)`



### `value::Decimal`

*Struct*

SQL Server `decimal(p, s)` / `numeric(p, s)`: the value is `mantissa / 10^scale`.

No range validation happens here (`precision` up to 38 digits fits in an `i128`).

**Fields:**
- `mantissa: i128` - Signed unscaled value: the digits of the number without the decimal point.
- `precision: u8` - Total number of digits, `1..=38`.
- `scale: u8` - Number of digits to the right of the decimal point.

**Traits:** Copy, Eq

**Trait Implementations:**

- **PartialEq**
  - `fn eq(self: &Self, other: &Decimal) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> Decimal`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Hash**
  - `fn hash<__H>(self: &Self, state: & mut __H)`



### `value::SqlString`

*Struct*

SQL Server character value (`char`, `varchar`, `nchar`, `nvarchar`).

Held as Unicode text; the `tds` module transcodes it to UTF-16LE or to code page 1252
according to the type of the column.

**Fields:**
- `text: String` - The Unicode text.

**Traits:** Eq

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **PartialEq**
  - `fn eq(self: &Self, other: &SqlString) -> bool`
- **Hash**
  - `fn hash<__H>(self: &Self, state: & mut __H)`
- **Clone**
  - `fn clone(self: &Self) -> SqlString`



### `value::Time`

*Struct*

SQL Server `time(s)`: time elapsed since midnight in 100 ns units, the finest
precision of `time(7)`. The declared scale lives in [`SqlType::Time`](crate::SqlType::Time).

**Fields:**
- `ticks_100ns: u64` - 100-nanosecond ticks since midnight.

**Traits:** Eq, Copy

**Trait Implementations:**

- **PartialEq**
  - `fn eq(self: &Self, other: &Time) -> bool`
- **Clone**
  - `fn clone(self: &Self) -> Time`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **Hash**
  - `fn hash<__H>(self: &Self, state: & mut __H)`



### `value::Value`

*Enum*

A SQL Server value in memory.

Equality is **structural** (handy in tests); it is not SQL comparison, which is
three-valued and collation-aware (`compare`). No `Eq` because of `f32`/`f64`.

**Variants:**
- `Null` - SQL Server `NULL`, whatever the type.
- `Bit(bool)` - SQL Server `bit`.
- `I8(u8)` - SQL Server `tinyint` (unsigned, `0..=255`; the name `I8` is kept from the module plan).
- `I16(i16)` - SQL Server `smallint`.
- `I32(i32)` - SQL Server `int`.
- `I64(i64)` - SQL Server `bigint`.
- `Decimal(Decimal)` - SQL Server `decimal` / `numeric`.
- `F64(f64)` - SQL Server `float`.
- `F32(f32)` - SQL Server `real`.
- `Money(i64)` - SQL Server `money` and `smallmoney`: the amount multiplied by 10 000 (four decimals).
- `String(SqlString)` - SQL Server `char`, `varchar`, `nchar`, `nvarchar`.
- `Bytes(Vec<u8>)` - SQL Server `binary`, `varbinary`.
- `Date(Date)` - SQL Server `date`.
- `Time(Time)` - SQL Server `time`.
- `DateTime(DateTime)` - SQL Server `datetime` and `smalldatetime`.
- `DateTime2(DateTime2)` - SQL Server `datetime2`.
- `DateTimeOffset(DateTimeOffset)` - SQL Server `datetimeoffset`.
- `Guid([u8; 16])` - SQL Server `uniqueidentifier`: the 16 bytes in the order SQL Server stores and

**Trait Implementations:**

- **Clone**
  - `fn clone(self: &Self) -> Value`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`
- **PartialEq**
  - `fn eq(self: &Self, other: &Value) -> bool`
