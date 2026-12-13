# Conformance fixtures

These files define shared expected classifications for implementations of the JFI working draft. They exercise the written rules; they do not replace the specification or prove complete conformance.

| File | Profile | Purpose |
| --- | --- | --- |
| [core.json](core.json) | `jfi-core/0.1` | Original core and optional strict JSON-text adapter cases |
| [standard.json](standard.json) | `jfi-standard/0.1` | Core behavior plus the six included string formats |
| [data-url.json](data-url.json) | `jfi-data/0.1` | Experimental embedded data and inherited fallback behavior |

## Classification case shape

```json
{
  "id": "number-integer",
  "inputJson": "95",
  "expected": {
    "jsonType": "number",
    "format": null
  }
}
```

Each `inputJson` contains an entire JSON text as a string. This separates parsing the fixture container from parsing the input under test. Decode the input faithfully, select the file's profile, and classify the decoded value.

Compare every property specified in `expected`. For a successful data-url case this includes the required metadata and exact decoded byte length. A binding can return additional documented local metadata, but it must not contradict any required result. JSON object property order is irrelevant to result comparison.

Also verify that classification leaves the supplied value and its native type unchanged. Classification outputs never depend on localized display strings.

## Profile-specific expectations

Standard fixtures include the baseline inputs with their standard-profile expectations. In particular, an email, duration, or color that is text under core is recognized under standard. Always use the profile declared in the file; do not assume one profile's expected format applies to another.

The data profile inherits all standard behavior and inserts the data-url recognizer first. Run the standard cases against a data-profile implementation as well; the standard examples have no matching data URLs and therefore retain their expected results.

## Optional fieldset decoding cases

`fieldsetCases` in the core file apply to a strict JSON-text adapter when offered. Successful cases can specify exact string labels or expected descriptors for fields. An expected `labels` array denotes a set, not a required enumeration order.

Failure categories are `duplicate-name`, `fieldset-not-object`, `invalid-json`, and `invalid-unicode`. A binding may map its native exceptions into these categories. A decoder that rejects an unpaired surrogate as part of JSON decoding can map that failure to `invalid-unicode` for this suite.

## Boundaries and future contributions

The core file covers Unicode scalar boundaries and long-URL precedence. The embedded-data document additionally gives size-boundary recipes so the repository does not need megabyte-long fixture literals. Test those recipes when implementing that profile.

Add cases for valid values, close non-matches, Unicode and whitespace boundaries, ambiguous forms, and precedence. Use exact input strings rather than environment-dependent times or network resources. Fixture changes that alter existing expectations must follow the [profile versioning rules](../SPEC.md#10-versioning-and-extensions).
