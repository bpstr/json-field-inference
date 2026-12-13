# Standard display formats

**Profile:** `jfi-standard/0.1`  
**Status:** draft, 13 December 2026  
**Role:** recommended default profile, with all six approved additional formats enabled.

This document defines the additional string recognizers in the standard JSON Field Inference profile: `email`, `uuid`, `time`, `duration`, `color`, and `ip`. It supplements the base specification; it does not change `jfi-core/0.1`, its recognizers, or its fixtures.

## 1. Profile contract

The application selects the profile through its API contract or parser configuration. Producers still send ordinary JSON values. No per-field type declarations or profile properties are required in a fieldset.

All six native JSON types retain their existing meaning. Every format defined here applies only to a JSON string and returns an internal descriptor such as:

```json
{ "jsonType": "string", "format": "email" }
```

The original value remains a string and MUST remain unchanged. Parsed components may be retained separately as optional implementation metadata. Recognition does not establish a business constraint, validate a field's intended meaning, or authorize a network operation.

### Recognition order

After native JSON classification, strings MUST be checked in this exact order, stopping at the first successful recognizer:

1. `url`, using the unchanged core rule.
2. `date-time`, using the unchanged core rule.
3. `date`, using the unchanged core rule.
4. `email`.
5. `uuid`.
6. `time`.
7. `duration`.
8. `color`.
9. `ip`.
10. `longtext`, using the unchanged core rule.
11. `text`.

All six additional recognizers MUST consume the entire decoded string and accept only ASCII characters. They MUST NOT trim whitespace, normalize case or Unicode, repair input, infer from a label, or depend on locale, timezone, previous values, or network access. ASCII case alternatives are accepted only where stated below.

A failed recognizer is not an input error: classification continues to the next rule. A string ending in a line break therefore fails these recognizers and receives `longtext` through the core fallback. Use a full-match operation or verify complete input consumption; a regex end anchor alone is not a portable guarantee of this behavior.

The profile's numeric ranges and lexical exclusions below are recognition rules. They do not change JSON number handling or the source value.

## 2. Email — `email`

The string MUST consist of exactly one local part, one `@`, and one domain:

```text
email      = local-part "@" domain
local-part = atom *("." atom)
atom       = one or more atext characters
```

Here `atext` means ASCII letters, ASCII digits, or one of these characters:

```text
!#$%&'*+-/=?^_`{|}~
```

The local part MUST contain 1–64 ASCII characters. Its dot-separated atoms MUST be nonempty, so leading, trailing, and consecutive dots are excluded.

The domain MUST have at least two dot-separated labels. Each label contains 1–63 ASCII letters, digits, or hyphens and begins and ends with a letter or digit. The final label MUST contain at least one ASCII letter. The domain contains at most 253 characters, and the complete address contains at most 254 characters. These lengths count ASCII characters, which equal UTF-8 bytes for the accepted input.

No trailing domain dot, quoted local part, display name, comment, whitespace, domain literal, Unicode character, or `mailto:` prefix is accepted. Punycode-looking labels are checked only against this ASCII grammar; inference performs no IDNA conversion or DNS lookup. The accepted language deliberately excludes some email addresses supported by broader email standards.

| Input | Result |
| --- | --- |
| `person@example.com` | `email` |
| `first.last+reports@example.co.uk` | `email` |
| `o'hara@example.com` | `email` |
| `User@EXAMPLE.COM` | `email`; original case retained |
| `x#y@example.com` | `email` |
| `.person@example.com` | `text` |
| `person..name@example.com` | `text` |
| `"person name"@example.com` | `text` |
| `person@localhost` | `text` |
| `person@[192.0.2.1]` | `text` |
| `person@example.123` | `text` |

**Presentation:** show the original address, optionally with a contact action. If constructing a `mailto:` URI, encode the address according to RFC 6068 instead of concatenating it unescaped: valid local-part characters include `?`, `#`, `%`, `&`, and `=`. Recognizing an address makes no claim that its mailbox exists.

**Sources:** RFC 5322 section 3.2.3 supplies the dot-atom character set [1]; RFC 5321 describes SMTP address forms and size limits [2]. The two-label domain requirement, final-label restriction, and exact limits are JFI profile choices. RFC 6068 defines the separate URI encoding rules [3].

## 3. UUID — `uuid`

Ordinary UUIDs MUST match this representation, where `hex` is an ASCII hexadecimal digit:

```text
8hex "-" 4hex "-" version 3hex "-" variant 3hex "-" 12hex
```

- `version` is one digit from `1` through `8`.
- `variant` is `8`, `9`, `A`, `B`, `a`, or `b`.
- Hexadecimal letters may use either ASCII case.

In addition, the recognizer MUST accept the exact nil and max UUID spellings below, allowing either ASCII case for every `f` in the max value:

```text
00000000-0000-0000-0000-000000000000
ffffffff-ffff-ffff-ffff-ffffffffffff
```

The nil UUID remains a JSON string; it MUST NOT become JSON null. Braces, unhyphenated forms, a `urn:uuid:` prefix, other variants, version zero outside nil, and future versions outside the max sentinel are excluded.

Recognition checks the representation and designated version/variant bits. It does not validate UUID generation, uniqueness, a version-specific timestamp, or other internal semantics. Version 2 is accepted as the registered DCE Security subtype, whose generation rules are outside this profile.

| Input | Result |
| --- | --- |
| `550e8400-e29b-41d4-a716-446655440000` | `uuid` |
| `0192b8e4-5c00-7000-8000-000000000001` | `uuid` |
| `00000000-0000-0000-0000-000000000000` | `uuid` |
| `FFFFFFFF-FFFF-FFFF-FFFF-FFFFFFFFFFFF` | `uuid` |
| `550e8400e29b41d4a716446655440000` | `text` |
| `{550e8400-e29b-41d4-a716-446655440000}` | `text` |
| `550e8400-e29b-91d4-a716-446655440000` | `text` |
| `550e8400-e29b-41d4-c716-446655440000` | `text` |

**Presentation:** show a copyable identifier. Preserve its original case and spelling.

**Source:** RFC 9562 defines the representation, registered versions and variants, and nil/max values [4]. The explicit supported-version selection is frozen for this JFI profile.

## 4. Time — `time`

The string MUST have this shape:

```text
HH ":" MM ":" SS ["." fraction]
```

Hours are `00`–`23`; minutes and seconds are `00`–`59`. Each component has exactly two ASCII digits. A fractional part, if present, contains one or more ASCII digits after the decimal point. There is no profile-imposed bound on the number of fractional digits.

Seconds are mandatory. A date, timezone offset, `Z` suffix, leap-second notation, `24:00:00`, and a decimal comma are excluded. This is a clock time, not an instant.

| Input | Result |
| --- | --- |
| `00:00:00` | `time` |
| `14:30:00` | `time` |
| `23:59:59` | `time` |
| `12:34:56.123456789` | `time` |
| `14:30` | `text` |
| `24:00:00` | `text` |
| `12:34:60` | `text` |
| `12:34:56Z` | `text` |
| `12:34:56+01:00` | `text` |
| `12:34:56.` | `text` |

**Presentation:** localize the clock display without attaching a date or converting timezones. Preserve the source's full fractional precision. A valid time with a long fraction remains `time` even when its string length exceeds the core longtext threshold.

**Source:** the `partial-time` production in RFC 3339 section 5.6 provides the underlying shape [5]. JFI explicitly excludes leap-second notation.

## 5. Duration — `duration`

Use the following grammar. Quoted letters are literal uppercase ASCII characters, square brackets mean an optional component, and `|` means alternatives:

```text
duration = "P" (days [timepart] | timepart)
days     = digits "D"
timepart = "T" (hours [minutes] [seconds] | minutes [seconds] | seconds)
hours    = digits "H"
minutes  = digits "M"
seconds  = digits ["." digits] "S"
digits   = one or more ASCII digits
```

At least one unit is required. `T`, when present, MUST be followed by a time component. Units appear no more than once and in the stated order. Leading zeros and zero-valued components are permitted. Only seconds may have a fractional part, with at least one digit on each side of its decimal point.

Hours, minutes, and other component quantities are nonnegative integers of unbounded lexical length; hours and minutes are not restricted like clock components. `PT128H` and `PT128M` are valid. Recognition MUST NOT require converting components into a bounded machine integer or floating-point number.

This format denotes an elapsed duration: a day is exactly 86,400 seconds, an hour is 3,600 seconds, and a minute is 60 seconds. A sign, years, calendar months, weeks, decimal commas, and lowercase markers are excluded. Advancing a local calendar date across a timezone change is not the meaning of `P1D`.

| Input | Result |
| --- | --- |
| `PT0S` | `duration` |
| `PT32M` | `duration` |
| `P1D` | `duration` |
| `P1DT2H3M4.500S` | `duration` |
| `PT128H` | `duration` |
| `P0001DT0002H` | `duration` |
| `P` or `PT` | `text` |
| `P1DT` | `text` |
| `P1M` or `P1W` | `text` |
| `PT1.5H` | `text` |
| `-PT32M` | `text` |
| `PT1S2M` | `text` |

**Presentation:** show elapsed units or a localized duration. Keep the original value and all fractional digits. If an optional formatter computes a total, it must handle precision and range explicitly; classification itself requires no arithmetic conversion.

**Source:** XSD 1.1 `dayTimeDuration` provides a fixed day/hour/minute/second duration model [6]. JFI uses its own narrower unsigned lexical grammar and does not inherit XML whitespace processing or its broader lexical alternatives.

## 6. Color — `color`

The complete string MUST be `#` followed by exactly six or eight ASCII hexadecimal digits. Either ASCII case is accepted.

- Six digits mean `RRGGBB`, with full opacity.
- Eight digits mean `RRGGBBAA`: alpha is last.
- Each two-digit channel represents a value from `00` through `FF`.
- RGB channels are sRGB; alpha `00` is transparent and `FF` is opaque.

Three- and four-digit shorthand, CSS color names, CSS functions, an omitted `#`, and additional whitespace are excluded.

| Input | Result |
| --- | --- |
| `#336699` | `color` |
| `#AABBCC` | `color` |
| `#33669980` | `color` |
| `#00000000` | `color` |
| `#369` or `#3698` | `text` |
| `336699` | `text` |
| `#GG6699` | `text` |
| `rgb(51 102 153)` or `red` | `text` |

**Presentation:** show a swatch alongside the original value; the swatch alone does not replace the readable value.

**Source:** CSS Color 4 specifies these hexadecimal channel orders and meanings [7]. JFI selects only its six- and eight-digit forms and freezes their behavior here.

## 7. IP address — `ip`

The complete string MUST be either of the following:

- **IPv4:** exactly four ASCII decimal octets separated by dots. Each octet is `0`–`255`, with no leading zero unless the octet is exactly `0`.
- **IPv6:** a bare address satisfying the `IPv6address` production in RFC 3986 section 3.2.2, including compressed notation and a final strict IPv4 component. ASCII hexadecimal letters may use either case.

For IPv6, each hexadecimal group has one to four digits. A final dotted IPv4 component counts as two groups. Without `::` the address represents exactly eight groups; a single `::` replaces at least one omitted group. More than one `::` is excluded. The RFC grammar is authoritative for the recognized address shape.

Brackets, zone identifiers, CIDR suffixes, and a separately encoded port are excluded. The recognizer does not split a trailing portion of a syntactically valid IPv6 address into a port. A source such as `2001:db8::1:443` is an IPv6 address if it satisfies the address grammar.

| Input | Result |
| --- | --- |
| `192.0.2.1` | `ip` |
| `0.0.0.0` | `ip` |
| `2001:db8::1` | `ip` |
| `::1` | `ip` |
| `::ffff:192.0.2.128` | `ip` |
| `192.168.001.1` | `text` |
| `256.0.0.1` or `127.1` | `text` |
| `[::1]` | `text` |
| `fe80::1%eth0` | `text` |
| `192.0.2.1/24` | `text` |
| `192.0.2.1:8080` | `text` |
| `2001::db8::1` | `text` |

**Presentation:** show a copyable address, preserving its original spelling. An implementation may retain the address family as optional metadata, but the portable format is `ip` for both families. No reachability, locality, or hostname lookup is implied; an address is not automatically a URL.

**Source:** RFC 3986 section 3.2.2 defines the strict IPv4 and IPv6 productions [8]. JFI uses bare addresses rather than bracketed URI host notation.

## 8. Fixtures and compatibility

The companion [standard fixtures](../fixtures/standard.json) contain **128 classification cases**: the original 64 core inputs, with the three formerly disabled email/duration/color examples updated for standard, plus 64 additional extension cases. Native JSON cases and the existing URL/date/date-time/longtext rules are retained.

Each case contains `inputJson`, a JSON document encoded as a string, and an expected `{jsonType, format}` descriptor. Decode the embedded document before classification; the fixture envelope must not cause earlier coercion. In every case the supplied source value must remain unchanged.

The eight strict fieldset-decoding cases remain shared in the core fixtures and are not duplicated here. A classifier over already decoded values need not implement a strict JSON-text adapter or recover information lost by an earlier decoder.

These are seed conformance fixtures, not an exhaustive proof of correctness. Implementations should also exercise all written boundaries, complete-string matching, unchanged source values, and consistent behavior across locale and timezone settings. The suite includes email length boundaries and time/duration values longer than the longtext threshold to check recognizer precedence.

All six additions are enabled in the recommended standard profile. An implementation advertising `jfi-standard/0.1` MUST implement the complete profile; one that implements only core should advertise `jfi-core/0.1`. Any change to recognition grammar, precedence, or supported formats requires a new profile identifier. No production parser is included by this document or fixture file.

## References

The referenced standards establish the underlying representations. JFI's accepted subsets and display conventions are specified above.

1. [RFC 5322 — Internet Message Format, section 3.2.3](https://www.rfc-editor.org/rfc/rfc5322.html#section-3.2.3).
2. [RFC 5321 — Simple Mail Transfer Protocol, sections 4.1.2 and 4.5.3.1](https://www.rfc-editor.org/rfc/rfc5321.html#section-4.1.2).
3. [RFC 6068 — The `mailto` URI Scheme, section 2](https://www.rfc-editor.org/rfc/rfc6068.html#section-2).
4. [RFC 9562 — Universally Unique IDentifiers, sections 4, 5.9, and 5.10](https://www.rfc-editor.org/rfc/rfc9562.html#section-4).
5. [RFC 3339 — Date and Time on the Internet: Timestamps, section 5.6](https://www.rfc-editor.org/rfc/rfc3339.html#section-5.6).
6. [W3C XML Schema 1.1 Part 2 — `dayTimeDuration`](https://www.w3.org/TR/xmlschema11-2/#dayTimeDuration), with the duration lexical grammar and fixed-unit mappings in the same specification.
7. [CSS Color Module Level 4, 7 December 2026 draft — hexadecimal notation](https://www.w3.org/TR/2026/CRD-css-color-4-20261207/#hex-notation).
8. [RFC 3986 — Uniform Resource Identifier: Generic Syntax, section 3.2.2](https://www.rfc-editor.org/rfc/rfc3986.html#section-3.2.2).
