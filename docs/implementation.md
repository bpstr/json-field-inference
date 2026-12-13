# Implementation notes

The first implementation should be a small pure classifier over decoded JSON values. Keep JSON-text decoding, display classification, and rendering as separate operations. The exact recognizers are in the [core specification](../SPEC.md), [standard profile](standard-formats.md), and [experimental data profile](embedded-data.md).

## Public interface

```text
classify(value, profile = "jfi-standard/0.1") -> descriptor
inspectFields(fieldset, profile = "jfi-standard/0.1") -> field descriptors
```

`classify` returns `jsonType` and `format`. The data-url extension additionally returns its specified metadata. An implementation may expose parsed components for other formats as optional internal data, but may not replace the original value or invent additional semantics.

`inspectFields` visits the immediate values of a JSON object. Recursive traversal is an optional convenience API. A recursive visitor applies the same classifier separately to each value, preserves array order and exact object keys, and does not infer a column schema from an array's first item.

The requested profile is explicit application configuration. Reject an unknown or unsupported identifier; silently running a different profile would invalidate the agreement between implementations. A UI may always choose plain presentation for a recognized value without changing its classification.

## Suggested internal structure

1. Dispatch on native JSON type. Retain all six distinctions, including empty objects and arrays.
2. Select the profile's ordered string recognizers.
3. Run whole-string lexical checks and any required component checks.
4. Return the first match; otherwise apply the fixed longtext/text fallback.
5. Pass the original value and descriptor to the renderer.

A recognizer returns match or no match. A recognized format is not a request to perform I/O. Invalid JSON, unsupported profiles, and operational resource-limit failures are separate error categories; an ordinary string failing a recognizer is normal input.

## Portability details

- **Match the entire value.** Regex engines can treat a final newline differently around `$`. Use full-match APIs or explicit end-of-input checks. Use ASCII digit and hex sets, not language-dependent character classes.
- **Preserve native types.** Generic host-language tests must not accidentally classify a boolean as a number, null as an object, or an empty object as an array.
- **Count Unicode scalars.** Count the decoded string, excluding surrogate code points. Byte length, storage-unit length, and visible grapheme count do not implement the specified threshold.
- **Validate the calendar.** A shape match alone does not establish a date. Do not rely on a date constructor that accepts or rolls over invalid components.
- **Preserve fractions.** Timestamp, time, and duration fractions can have more digits than a native date or floating-point representation retains. Classification should scan or retain components without narrowing them.
- **Do not inherit permissive decoders.** URI, email, IP, date, and Base64 utilities may accept input beyond the selected JFI grammar. They are implementation helpers, not the recognition contract.
- **Avoid unbounded numeric conversion.** Duration components can be long decimal strings. Lexical recognition does not need to convert them into a machine integer or total seconds.
- **Keep resource policy explicit.** An API may limit request bytes, nesting, or field count before inference. Report those limits independently. The data profile's fixed decoded-size ceiling is part of that specific recognition rule.

Use bounded scans where practical. The longtext rule must not short-circuit recognition of a long URL or another more specific valid format. Avoid regular expressions whose behavior becomes disproportionately expensive on long near-matches.

## Optional strict JSON-text adapter

A binding may offer `parseFieldset(jsonText)` in addition to the value-only API. Such an adapter must follow the [input contract](../SPEC.md#3-fieldset-and-input-contract), including duplicate decoded-name detection and valid Unicode.

An already-decoded map cannot reveal duplicate names overwritten by its decoder. Similarly, a classifier cannot restore numeric precision lost before it was called. Document the decoder's responsibility and numeric limits. If exact source-value preservation is promised, use a lossless numeric representation or retain the source number token. [RFC 8259](https://www.rfc-editor.org/rfc/rfc8259.html#section-6) describes the relevant number-interoperability limits.

The strict decoding cases in the core fixtures apply when this adapter is offered. They do not require every classifier package to ship a custom JSON parser.

## Rendering

Renderers receive the original value, descriptor, and application settings. Escaping and layout belong to the target UI framework. A date-time may use a viewer timezone; a calendar date and a clock-only time must not receive an invented timezone conversion.

An email renderer must correctly construct and encode its `mailto:` target; accepted local parts can contain URI-significant characters. An IP descriptor does not imply a web server or reachable host. A color swatch should retain the source text and expose the value accessibly.

For `data-url`, metadata describes a declared media type and encoded bytes. Preview requires the separate checks in [Embedded data](embedded-data.md#optional-image-preview-pipeline). A format match alone must not trigger an image decoder, document embedding, playback, download, or external request.

## Implementation sequence

1. Implement core dispatch, preservation, and core string recognizers. Run the core classification fixtures and any applicable text-adapter cases.
2. Add the six standard recognizers and run the complete standard fixture file with the standard profile selected.
3. Compare results across at least two language bindings using the same fixture bytes. Include locale/timezone variation, exact threshold boundaries, and source-value preservation.
4. Implement data-url recognition only when needed. Run its fixtures and the documented size-boundary recipes, then build image preview as a separate application capability.

Possible initial bindings include PHP, TypeScript, Go, and Python. A conformance claim should identify the implemented profiles, fixture revision, optional adapter support, and documented operational limits.
