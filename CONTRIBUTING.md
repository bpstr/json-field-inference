# Contributing

JFI standardizes deterministic display inference over ordinary JSON. Contributions should keep the submitted fieldset simple, preserve original values, and make behavior reproducible across languages.

## Specification changes

A recognizer proposal should include:

- Its format name and the exact whole-string language it accepts.
- Its position in the profile's recognition order.
- Native type and source-preservation behavior.
- Positive examples, near-misses, and boundary cases.
- A useful rendering behavior and any interpretation that remains an application responsibility.
- Primary sources for adopted syntax and explicit notes about narrower JFI choices.

Avoid locale-dependent, label-dependent, history-dependent, network-dependent, or probabilistic inference. Do not add a mandatory wrapper or declaration to each field.

The core and standard profiles define fixed behavior. A change to accepted values, precedence, or classification thresholds requires a distinct profile identifier. Editorial clarifications and additional fixtures for unchanged rules can retain the profile identifier. Experimental status does not authorize silently changing the meaning of an existing identifier.

## Language bindings

Implement the shared result contract and run the applicable [fixtures](fixtures/README.md). Document supported profiles, the default profile, decoder assumptions, optional strict text-adapter support, and operational limits. Keep renderer dependencies outside the classifier where possible.

Use the original JSON values as the source of truth. Parsed components are derived metadata. A display-format result does not establish business validity, a resource's existence, or permission to load or execute its contents.

## Current priorities

1. Implement and compare small core/standard parsers in two languages.
2. Expand edge cases discovered during implementation without broadening the existing rules.
3. Document application rendering examples and accessible fallback behavior.
4. Evaluate the experimental data-url profile separately from image-preview implementations.

The repository is distributed under the [MIT license](LICENSE).
