# JSON Field Inference specification

## Shared model and core profile, draft 0.1

**Status:** proposal for implementation and review, 13 December 2026.  
**Core profile identifier:** `jfi-core/0.1`.  
**Recommended application profile:** `jfi-standard/0.1`, which adds the [six approved formats](docs/standard-formats.md). The optional [embedded-data profile](docs/embedded-data.md) remains experimental.

## 1. Purpose

JFI defines a small, deterministic convention for displaying user-defined JSON fields without requiring a field schema or a type declaration for every value.

A producer supplies an ordinary object. Its keys are labels and its values are ordinary JSON values. A consumer reads each value's native JSON type, recognizes a few precisely specified string formats, and chooses an appropriate presentation.

```json
{
  "fields": {
    "Score": 95,
    "Passed": true,
    "Report": "https://example.com/report/123",
    "Checked at": "2026-12-13T14:00:00+01:00",
    "Review date": "2026-12-16",
    "Notes": "The mobile check passed after reducing the initial page download size.",
    "Details": "Initial download reduced.\nMobile check passed.",
    "Reviewer": null
  }
}
```

The transmitted and stored fieldset remains this object. There is no required `type`, `label`, `value`, `$schema`, or version property inside it. The surrounding API chooses where the fieldset appears; the property name `fields` is illustrative.

The central rule is:

> Preserve the value. Derive a display format. Let the application render it.

JFI is appropriate for report details, integration metadata, task attributes, logs, agent-produced summaries, and generic inspectors. It deliberately leaves required fields, business constraints, permissions, and persistence rules to the surrounding application.

## 2. Three separate concepts

1. **JSON type:** one of `null`, `boolean`, `number`, `string`, `array`, or `object`.
2. **Display format:** for a string, one of `url`, `date-time`, `date`, `longtext`, or `text` in this core profile.
3. **Presentation:** the application's actual link, localized date, multiline text, number formatting, or other UI.

A URL remains a string. A calendar date remains a string. Inference MUST NOT replace either with a language-specific URL or date object in the original fieldset.

The parser still has a small shared vocabulary. Producers do not have to declare that vocabulary for individual fields or register fields in advance.

JSON already supplies the six native types [1]. JSON Schema separately provides a `format` annotation mechanism [4]. JFI's proposed contribution is a convention for deriving display formats directly from values when no per-field schema is supplied.

### Meaning of type safety

JFI preserves native type distinctions: `95` is a number and `"95"` is a string. It cannot establish that a field named `Score` must always contain a number, must fall within a range, or must be present. Those constraints require an application contract.

Likewise, `"2026-12-16"` could be a date or the literal title of a document. The core applies its agreed display convention; it cannot recover the producer's intent.

## 3. Fieldset and input contract

The following requirements define the proposed profile. Capitalized MUST and MUST NOT describe requirements of this proposal; SHOULD describes a recommendation.

The required classifier API consumes already-decoded JSON values; a library does not have to supply a JSON decoder. The calling application is responsible for faithful decoding and the data preconditions below. A library may also offer a strict JSON-text adapter; the explicit decoding requirements apply to that adapter. A value-only classifier cannot detect members discarded or numbers rounded by an earlier decoder.

- The fieldset MUST be a JSON object. Empty fieldsets are valid.
- Keys are exact, case-sensitive decoded strings. The parser MUST NOT trim, translate, normalize, or slugify them. Empty labels are permitted by core; an API may constrain them separately.
- Object member names MUST be unique after JSON string decoding, at every object depth. Thus `"A"` and `"\u0041"` are duplicates. A raw-JSON adapter MUST detect duplicates before converting members into an overwriting map.
- JSON text adapters MUST accept standard UTF-8 JSON syntax and reject malformed JSON, comments, trailing commas, non-JSON numeric literals, invalid UTF-8, and unpaired Unicode surrogates. This profile rejects an initial byte order mark.
- A missing key, `null`, `false`, `0`, `""`, `[]`, and `{}` are distinct. Decoding MUST retain those distinctions, including empty arrays versus empty objects and string object keys that resemble numbers.
- No object key is reserved by JFI. An object containing keys named `type` and `value` remains an ordinary object.
- Inference MUST NOT depend on a label, neighboring fields, previous values, locale, system timezone, current time, or network access.

JSON objects do not provide a portable ordering contract [1]. A renderer may retain observed order where available, but JFI does not promise a shared display order. Arrays retain their order.

Because labels are also keys, renaming a label changes its identity within the fieldset, and duplicate labels cannot coexist. Applications needing durable field IDs, independently translated labels, or a prescribed order must handle those concerns separately.

## 4. Core result contract

The portable classification result has two properties:

```json
{
  "jsonType": "string",
  "format": "url"
}
```

`jsonType` MUST be one of the six JSON types. `format` MUST be one of the five core string formats for strings and JSON `null` for all other types. Here `null` means that no additional format was inferred; it does not change the value's JSON type.

A language binding may expose a convenience field kind such as `url`, `number`, or `boolean`. Its value is `format` for strings and `jsonType` otherwise.

The classification is internal metadata, not a required replacement wire representation. A consumer may attach it to an in-memory node or retain it separately. The original value remains authoritative.

| Input | JSON type | Display format | Example presentation |
| --- | --- | --- | --- |
| `95` | `number` | `null` | Number |
| `true` | `boolean` | `null` | Boolean state |
| `null` | `null` | `null` | Empty-value indicator |
| `"Passed"` | `string` | `text` | Plain text |
| `"Line one\nLine two"` | `string` | `longtext` | Multiline text |
| `"https://example.com/report/123"` | `string` | `url` | Link |
| `"2026-12-16"` | `string` | `date` | Calendar date |
| `"2026-12-13T14:00:00+01:00"` | `string` | `date-time` | Date and time |
| `[]` | `array` | `null` | List or generic JSON view |
| `{}` | `object` | `null` | Group or generic JSON view |

Arrays and objects have defined native classifications. Recursive rendering is optional; when implemented, it MUST apply these same rules independently to each child value. It MUST NOT infer that every member of an array has the format of its first member, or interpret an arbitrary object as a special domain record.

## 5. Deterministic pipeline

The recognizer sequence below defines `jfi-core/0.1`. The [standard profile](docs/standard-formats.md) supplies its complete expanded sequence; named profiles share the native-type, preservation, and fallback rules here.

1. **Receive a decoded fieldset.** The caller, or an optional JSON-text adapter, preserves JSON distinctions and applies the input contract.
2. **Classify the native value.** Non-string values keep their native type without string recognition.
3. **Recognize complete strings in a fixed order.** Stop at the first successful recognizer.
4. **Return a descriptor alongside the unchanged value.** Parsed components may be retained as optional local metadata.
5. **Render.** Apply locale, display timezone, visual style, and interaction choices after classification.

The classifier itself is pure:

```text
classifyCore(value):
    type = nativeJsonType(value)

    if type != string:
        return { jsonType: type, format: null }

    if matchesCoreUrl(value):
        format = url
    else if matchesCoreDateTime(value):
        format = date-time
    else if matchesCoreDate(value):
        format = date
    else if containsCoreLineBreak(value) or unicodeScalarCount(value) >= 256:
        format = longtext
    else:
        format = text

    return { jsonType: string, format: format }
```

All recognizers operate on the complete decoded string. They MUST NOT trim whitespace, search for a matching substring, normalize Unicode, repair a malformed value, or invoke a natural-language parser. Case-insensitivity is allowed only where explicitly specified below.

A string that fails a recognizer continues to the next rule. It is not an input error. A failed URL or date therefore becomes `text` or `longtext`, depending on its length and line breaks.

## 6. String recognition rules

### 6.1 URL

Core recognizes a deliberately conservative ASCII HTTP(S) subset. This avoids delegating the accepted language to whichever URL utility happens to ship with a runtime. Values outside this subset are not necessarily invalid URLs; they simply receive ordinary text presentation in core.

The complete string MUST have this structure:

```text
scheme://host[:port][path][?query][#fragment]
```

The requirements are:

- `scheme` is ASCII case-insensitive `http` or `https`, immediately followed by `://`.
- Every character is ASCII. Whitespace, control characters, and backslashes are disallowed. Raw non-ASCII text is not repaired or encoded by inference.
- The authority contains a nonempty host and an optional port. User information, including a username without a password, is excluded.
- A port, if present, contains one or more ASCII decimal digits with numeric value from `0` through `65535`. An empty port is excluded.
- A host is one of the three forms specified below. Host percent escapes are excluded.
- The path, query, and fragment follow the RFC 3986 component syntax [3]. Every percent escape has exactly two following ASCII hexadecimal digits.

Allowed host forms:

1. **IPv4:** exactly four decimal octets, each from `0` through `255`, separated by dots. An octet has no leading zero unless it is exactly `0`.
2. **IPv6:** a bracketed IPv6 address satisfying the RFC 3986 IPv6 grammar. Zone identifiers and IPvFuture are excluded.
3. **ASCII name:** one or more dot-separated labels, with each label containing 1–63 ASCII letters, digits, or hyphens, and beginning and ending with a letter or digit. The entire name has at most 253 characters. Empty labels and a trailing dot are excluded. Single-label names such as `localhost` are allowed. The final label MUST NOT consist entirely of digits or match case-insensitive `0x[0-9a-f]*`. Numeric addresses must qualify through the IPv4 rule instead.

The final-label restriction avoids some host forms that browser URL processing interprets as noncanonical IPv4 or rejects [5]. ASCII names, including punycode-looking labels, are classified lexically; core performs no DNS lookup or Unicode domain conversion and makes no claim that a host exists.

For implementing the tail without a general URI validator: a path is empty or starts with `/`. Its other allowed characters are ASCII letters, digits, `-._~!$&'()*+,;=:@/`, and valid percent escapes. A query or fragment uses that same set plus `?`. A literal `#` introduces the sole fragment delimiter and cannot occur again unescaped. Raw square brackets in a query must be percent encoded to qualify.

Examples:

- `https://example.com/report/123` → `url`
- `HTTP://localhost:8080/health` → `url`
- `https://example.com/a%20b` → `url`
- `https://[::1]/` → `url`
- `example.com`, `/report/123`, `https://user@example.com/`, `https://127.1/` → `text`
- `https://example.com/árvíz` and `https://example.com/?ids[]=1` → `text` under this deliberately narrow profile

This profile recognizes web links, not arbitrary URI schemes. `mailto:`, `tel:`, `data:`, and `javascript:` do not match.

### 6.2 Date-time

Core recognizes a documented subset of RFC 3339 [2], using this shape:

```text
YYYY-MM-DD(T|t)HH:MM:SS[.fraction](Z|z|+HH:MM|-HH:MM)
```

Parentheses contain alternatives and square brackets mark optional components. The brackets and parentheses are not literal input; the `T` or `t` separator and a UTC designator or numeric offset are required.

- The date must satisfy section 6.3.
- Hours are `00`–`23`; minutes and seconds are `00`–`59`.
- Seconds are mandatory. The fraction, if present, contains a decimal point followed by one or more ASCII digits.
- A UTC designator or numeric offset is mandatory. Numeric offset hours are `00`–`23` and minutes `00`–`59`.
- `T`/`t` and `Z`/`z` are accepted. Spaces cannot replace `T`.
- This first profile excludes year zero, leap-second notation, and the special `-00:00` offset. These are explicit profile choices; the recognizer does not claim complete RFC 3339 support.

In RFC 3339, `-00:00` can identify a known UTC instant while indicating that the source's local offset is unknown [2]. Its exclusion here is a scope decision.

Fractional digits MUST remain intact in the source value. A renderer may show fewer digits, but MUST NOT overwrite the source with a lower-precision native date representation.

Examples:

- `2026-12-13T14:00:00+01:00` → `date-time`
- `2026-12-13t13:00:00.1234567890z` → `date-time`
- `2026-12-13T14:00:00` → `text`
- `2026-12-13 14:00:00Z` → `text`

### 6.3 Date

Core recognizes exactly `YYYY-MM-DD`, with ASCII digits, year `0001`–`9999`, and a real Gregorian calendar date. Months and days are zero-padded. Calendar validation is required after checking the shape; a runtime that silently rolls an out-of-range day into another month is unsuitable without additional checks.

A year is a leap year when divisible by 4, except years divisible by 100 that are not divisible by 400.

- `2024-02-29` → `date`
- `2026-02-29` → `text`
- `2026-2-9`, `12/13/2026`, and `13 December 2026` → `text`

A calendar date has no timezone. Its renderer MUST NOT turn it into UTC midnight and then shift it into the viewer's timezone. A date-time may be converted to the viewer's timezone; a date retains its calendar day.

### 6.4 Long text and text

After the more specific recognizers fail, a string is `longtext` when either:

- it contains at least **256 Unicode scalar values**, or
- it contains `U+000A` (LF), `U+000D` (CR), `U+2028`, or `U+2029`.

Otherwise it is `text`. Empty strings are `text`.

Count decoded Unicode scalar values, not encoded bytes, UTF-16 code units, or grapheme clusters. No Unicode normalization is performed. A sequence of 128 supplementary-plane emoji therefore remains `text` if it contains no listed line break.

The threshold is a proposed display convention, not a semantic property of text. Under this rule the original short `Notes` example is `text`; its label does not make it `longtext`. A renderer can still wrap text to fit its layout.

A URL longer than 256 characters remains `url` because URL recognition occurs earlier.

## 7. Preservation and numeric behavior

The classifier MUST NOT coerce strings into numbers, booleans, nulls, objects, or arrays. `"00128"`, `"true"`, `"null"`, and `"[1,2]"` remain strings. Numeric values MUST NOT be interpreted as timestamps, currencies, percentages, or measurements without a separate application rule.

Classification performs no numeric conversion. JSON decoding and storage precision are an explicit responsibility of the calling API or its text adapter. A value-only classifier cannot repair precision already lost before it was called.

When exact source-value preservation is promised, use a lossless numeric representation or retain the original number token. A text adapter MUST document and explicitly report unsupported numeric limits instead of silently rounding or overflowing. The commonly interoperable exact integer range for binary64 implementations is `-(2^53-1)` through `2^53-1`; arbitrary decimals and larger numbers need separate care [1].

"Unchanged" means unchanged values and types during inference. It does not promise byte-identical JSON serialization, identical escape spelling, or retained object-member order. Preserve the original document separately when those are required.

## 8. Rendering contract

Classification is locale-independent. Renderers receive the value, descriptor, and application display settings.

- **URL:** display the actual parsed scheme and host, retaining a relevant port, for example `https://example.com`. The target uses the complete URL. Keep the complete source available for inspection and copying. Do not fetch a page to determine the field's format.
- **Date:** localize the calendar date without timezone conversion.
- **Date-time:** apply the configured display timezone and locale, while retaining the original value and offset. A numeric offset does not specify a named timezone's future rules.
- **Long text:** preserve line breaks and apply the application's wrapping or expansion behavior.
- **Boolean, number, null:** use the application's normal presentation while keeping `false`, zero, and null distinct.
- **Arrays and objects:** use a list, group, or generic inspector without guessing domain semantics.

Labels and text are displayed as text, with the escaping appropriate to the UI framework. Core does not interpret HTML or Markdown, load images, or turn file extensions into content-type assertions. Automatic URL recognition authorizes no network request.

An application may suppress rich presentation for a particular field, such as a document title that resembles a date. That is a local rendering choice and does not change the core classifier result or require a new field payload.

## 9. Approved formats and experimental embedded data

The following six formats are approved and enabled together in the recommended `jfi-standard/0.1` profile: `email`, `uuid`, `time`, `duration`, `color`, and `ip`. Their exact syntax, exclusions, precedence, rendering notes, and sources are defined in [Standard formats](docs/standard-formats.md).

The original `jfi-core/0.1` vocabulary remains unchanged. In a standard-profile result, the `format` property may also contain any of these six names; native JSON types and value preservation do not change.

An experimental `jfi-data/0.1` profile additionally recognizes explicit Base64 data URLs as `data-url`. It is defined in [Embedded data](docs/embedded-data.md). Recognition describes the encoded envelope and its declared media type; it does not establish that the bytes form a valid or safe image. The data-url descriptor includes the metadata specified by that profile. It is not enabled by standard.

Money, percentages, phone numbers, coordinates, units, Markdown, HTML, and image-content recognition remain application features. The profiles do not infer those meanings from arbitrary strings or numbers.

## 10. Versioning and extensions

The application selects a profile through its API contract or parser configuration, outside the field payload. A producer sending only the values needs no profile property on every request.

`jfi-core/0.1` has fixed recognizers, precedence, exclusions, and a 256-scalar longtext threshold. Changing any of these can change the format of existing data and requires a distinct profile identifier. Updating a parser must not silently expand the original profile.

A named or custom profile declares its complete recognizer order. The standard profile places its approved recognizers after URL/date-time/date and before longtext/text; the experimental data profile inserts data-url first. Each extension must declare its name, exact accepted syntax, precedence, and positive and negative examples. Network-dependent or probabilistic recognizers are outside this model.

Unknown or unsupported extension formats fall back to ordinary text presentation. That is a rendering fallback, not proof that an implementation conforms to the extension profile. Exact agreement is promised only when consumers use the same profile and satisfy its input contract.

## 11. Implementation surface and shared fixtures

A small language binding needs only these conceptual operations:

```text
classify(value, profile = "jfi-standard/0.1") -> { jsonType, format }
inspectFields(fieldset, profile = "jfi-standard/0.1") -> field classifications
```

`inspectFields` visits the fieldset's immediate values. A recursive visitor or renderer may be offered separately. Native method names and return containers can follow each language's conventions.

The [core fixtures](fixtures/core.json) supply **64 classification cases** and **8 cases for an optional strict fieldset decoding adapter**. Separate [standard fixtures](fixtures/standard.json) and [data-URL fixtures](fixtures/data-url.json) record their profile-specific results; see the [fixture contract](fixtures/README.md). Each `inputJson` property contains a JSON document as a string, so the fixture loader cannot accidentally coerce its embedded test input before the implementation under test sees it. A value-only binding can use its caller's faithful decoder for the classification cases; the strict decoding cases apply only when that adapter is offered. Expected classification descriptors contain no localized output.

An implementation should verify:

1. Exact expected `jsonType` and `format` results.
2. Unchanged source values during classification.
3. Whole-string matching, negative date and URL cases, and recognizer precedence.
4. The 255/256 scalar boundary and supplementary-plane characters.
5. Preservation of null, false, zero, empty strings, empty arrays, and empty objects.
6. Consistent results across locale and timezone settings.
7. Distinct input errors for malformed fieldsets versus ordinary strings that fail format recognition.

These fixtures seed a shared conformance suite; they are not an exhaustive proof of conformance. Language implementations should add boundary cases against the written rules. This repository currently specifies behavior and conformance data. Production parser implementations are a subsequent step.

## 12. Recommended first release

Implement small bindings for the core and standard profiles, with the standard profile as the documented default. Check each binding against the shared fixtures before claiming parity. Keep presentation code separate from recognition and select the data profile explicitly when embedded-payload recognition is needed. See [Implementation notes](docs/implementation.md) for the suggested sequence.

The core promise is deliberately small: **ordinary JSON in; unchanged values plus predictable display formats out.**

## References

These sources establish the underlying JSON, URI, and timestamp behavior. The profile restrictions and defaults above are proposed JFI design decisions.

1. [RFC 8259 — The JavaScript Object Notation (JSON) Data Interchange Format](https://www.rfc-editor.org/rfc/rfc8259.html), especially sections 4, 6, and 8.
2. [RFC 3339 — Date and Time on the Internet: Timestamps](https://www.rfc-editor.org/rfc/rfc3339.html), especially sections 4.3, 5.6, and 5.7. JFI adopts an explicitly narrower profile.
3. [RFC 3986 — Uniform Resource Identifier (URI): Generic Syntax](https://www.rfc-editor.org/rfc/rfc3986.html), especially sections 3.2–3.5. JFI narrows host and scheme recognition.
4. [JSON Schema Draft 2020-12 — Semantic content with format](https://json-schema.org/draft/2020-12/json-schema-validation#section-7). Referenced as related terminology and prior art, not a dependency of the JFI wire representation.
5. [WHATWG URL Standard — Host parsing](https://url.spec.whatwg.org/#host-parsing). Background for avoiding ambiguous numeric host forms; this living standard is not the normative JFI recognition algorithm.
