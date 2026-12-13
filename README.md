# JSON Field Inference (JFI)

**Ordinary JSON values, predictable field display.**

JFI is a language-independent convention for displaying user-defined fields without requiring a field schema or a type declaration for every value. Producers send a plain object of labels and values. Consumers preserve those values and derive display formats from their content.

```json
{
  "fields": {
    "Score": 95,
    "Passed": true,
    "Report": "https://example.com/report/123",
    "Checked at": "2026-12-13T14:00:00+01:00",
    "Review date": "2026-12-16",
    "Contact": "person@example.com",
    "Reference": "550e8400-e29b-41d4-a716-446655440000",
    "Start time": "14:30:00",
    "Elapsed": "PT32M",
    "Accent": "#336699",
    "Address": "192.0.2.1",
    "Notes": "The mobile check passed after reducing the initial page download size."
  }
}
```

The fieldset remains unchanged for storage and transport. A consumer can display the report as a link, the review date as a localized calendar date, and the accent as a color swatch. No additional properties are required in the submitted object.

## The model

JFI separates three concerns:

1. **Native JSON type:** string, number, boolean, null, array, or object.
2. **Inferred display format:** a precise interpretation of a string, such as `url` or `date`.
3. **Rendering:** the application's locale, timezone, wrapping, and interaction choices.

The parser returns a small internal descriptor:

```json
{
  "jsonType": "string",
  "format": "url"
}
```

The descriptor is derived metadata, not a required wire wrapper. Non-string values keep their native type and use `format: null`.

## Profiles

An application selects one profile in its API contract or parser configuration. Producers still send ordinary JSON. Libraries should default to the standard profile; an explicitly requested unsupported profile is an error.

| Profile | Included string formats | Status |
| --- | --- | --- |
| `jfi-core/0.1` | `url`, `date-time`, `date`, `longtext`, `text` | Original baseline |
| `jfi-standard/0.1` | Core plus `email`, `uuid`, `time`, `duration`, `color`, `ip` | Recommended default |
| `jfi-data/0.1` | Standard plus `data-url` | Experimental, explicitly selected |

These are working specification drafts. This repository contains definitions, examples, and conformance fixtures; production language packages are not yet included.

## Recognition pipeline

Read the native JSON type first. For strings, the standard profile tries these whole-string recognizers in order:

```text
url, date-time, date, email, uuid, time, duration, color, ip, longtext, text
```

The first match wins. Recognizers do not trim, repair, fetch, or reinterpret parts of a value. A failed recognizer continues to the next rule. A string becomes `longtext` after specific recognizers fail when it has a listed line break or at least 256 Unicode scalar values.

Examples of deliberate distinctions:

- `95` is a number; `"95"` stays text.
- `"2024-02-29"` is a date; `"2026-02-29"` stays text.
- A date retains its calendar day; a date-time can be displayed in a selected timezone.
- A long URL remains `url` because URL recognition precedes longtext.
- A missing key, null, false, zero, an empty string, an empty array, and an empty object remain distinct.
- Field names, locale, system timezone, previous values, and network availability never influence classification.

The URL profile deliberately uses a conservative ASCII HTTP(S) subset. Raw Unicode paths and unescaped query brackets fall back to text; see the [exact URL rules](SPEC.md#61-url).

## Embedded images and other data

An explicit data URL can carry a media declaration and Base64 bytes in one JSON string. The experimental profile recognizes this narrow form:

```text
data:<type>/<subtype>;base64,<payload>
```

It returns `data-url` with the declared media type, encoding, and decoded byte length. It validates canonical Base64 and applies a fixed 1 MiB decoded-size ceiling. Bare Base64 stays text.

Recognition does not validate the encoded image. For example, `data:image/png;base64,SGVsbG8=` declares PNG but contains the bytes for `Hello`. It qualifies as a data URL and must fail image preview validation.

Image preview is a separate, explicitly enabled application step using an allowed raster decoder and limits on bytes, dimensions, pixels, frames, memory, and processing time. SVG, HTML, PDF, audio, and video payloads receive no automatic embedding. Read the [embedded-data definition and rendering notes](docs/embedded-data.md).

## Documentation

- [Specification](SPEC.md): shared model, input contract, original core grammar, and versioning.
- [Standard formats](docs/standard-formats.md): the six additional formats, exact syntax, and precedence.
- [Embedded data](docs/embedded-data.md): experimental data URLs, Base64 rules, and the preview boundary.
- [Implementation notes](docs/implementation.md): parser structure, portability, and implementation sequence.
- [Conformance fixtures](fixtures/README.md): shared expected results for language bindings.
- [Example fieldset](examples/fields.json): ordinary JSON using the standard formats.
- [Contributing](CONTRIBUTING.md): proposing changes and adding implementations.

## Scope

JFI preserves native types and supplies consistent display conventions. The application defines required fields, value ranges, stable field identities, and other business constraints. Labels also serve as keys, so renaming a label changes its identity within the object. No portable object display order is implied.

## License

[MIT](LICENSE).
