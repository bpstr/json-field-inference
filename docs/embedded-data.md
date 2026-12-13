# Embedded data: experimental data-URL profile

**Profile:** `jfi-data/0.1`  
**Status:** experimental, explicitly selected by the application.  
**Base profile:** `jfi-standard/0.1`.

This proposal adds a `data-url` string format for explicitly encoded inline payloads. It does not enable image previews. A producer still supplies one ordinary JSON string; the source value is never replaced with decoded bytes or rewritten metadata.

```json
{
  "Thumbnail": "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAYAAAAfFcSJAAAAC0lEQVR4nGNgAAIAAAUAAXpeqz8AAAAASUVORK5CYII="
}
```

This example contains a complete 68-byte, 1-by-1 transparent RGBA PNG. Its presence does not make arbitrary values with the same media-type declaration valid images.

## Recognition and presentation are separate

The recognized format means: **a supported data-URL envelope contains a canonical Base64 payload of a permitted size**. It makes no claim that the declared media type is registered, that it matches the bytes, that an image can be decoded, or that the content is safe to open.

Bare Base64 is ordinary text. Strings such as `TWFu` can also be identifiers or user-entered text, and Base64 itself is an encoding rather than an image format. An explicit `data:` envelope supplies the context needed by this extension. RFC 2397 defines data URLs; this profile deliberately accepts a smaller language [1].

## Relationship to the standard profile

`jfi-data/0.1` extends `jfi-standard/0.1` by inserting the recognizer below **before the standard URL recognizer**. All other recognition rules, their relative precedence, native JSON classifications, and input requirements remain those of the standard profile.

On a miss, continue through the standard pipeline. A malformed or out-of-profile data URL is still a valid JSON string; its eventual format is usually `text` or `longtext`. Do not repair it, trim it, or report a JSON syntax error merely because this recognizer did not match.

Selecting this profile is an application configuration decision outside the field payload. No automatic rendering behavior follows from selection.

## Exact accepted syntax

The entire decoded string MUST have this form:

```text
data:<type>/<subtype>;base64,<payload>
```

The angle brackets identify components and are not literal characters.

1. The string MUST consist entirely of ASCII characters. No leading or trailing whitespace is allowed.
2. `data:` and `;base64` are ASCII case-insensitive. The comma immediately follows the marker.
3. Both `type` and `subtype` MUST match `[A-Za-z0-9][A-Za-z0-9._+-]{0,126}` in full. They are each 1–127 characters. This is a deliberately narrower subset of the media-type naming rules in RFC 6838 [3].
4. No media-type parameters, omitted type, default type, percent escapes, query component, or fragment component are supported. An additional semicolon, comma, `?`, or `#` cannot occur in the payload.
5. The payload MUST satisfy the canonical Base64 rules below and decode to at most **1,048,576 bytes**.
6. Recognition MUST NOT decode an image, look up a media-type registry, access the network, or depend on a platform's installed codecs.

No case folding is applied to the Base64 payload. Whitespace, including CR and LF, is forbidden anywhere in this accepted form. The original source string remains unchanged even when metadata uses lowercase media-type names.

The following valid data-URL forms are outside this first profile: non-Base64 data, media-type parameters, an omitted media type, and percent-encoded payload characters. They receive the standard fallback rather than a claim that the broader URL standard prohibits them.

### Canonical standard Base64

Use the standard alphabet from RFC 4648, including `+` and `/`. The URL-safe `-` and `_` alphabet is excluded [2].

An empty payload is permitted. Otherwise, the payload consists of complete four-character groups from the alphabet, optionally followed by exactly one of these final groups:

- Two alphabet characters followed by `==`, representing one final byte.
- Three alphabet characters followed by `=`, representing two final bytes.

Padding MUST NOT occur in any other position. Omitted required padding, excess padding, and characters outside the alphabet are rejected by this recognizer. An unpadded payload is permitted when it consists entirely of complete four-character groups.

Unused bits in the last encoded group MUST be zero. If the payload ends in `==`, the alphabet index of the last non-padding character must be divisible by 16. If it ends in `=`, that index must be divisible by 4. Thus `Zg==` is accepted, but `Zh==` is not; `Zm8=` is accepted, but `Zm9=` is not.

An implementation can validate the alphabet, group structure, and pad bits without allocating decoded bytes. Alternatively, strict decoding followed by standard padded Base64 encoding MUST reproduce the payload exactly. A decoder's general-purpose strict flag alone is insufficient unless it also enforces these canonical rules.

Browser parsing is not this algorithm: WHATWG Fetch percent-decodes data-URL bodies and uses forgiving Base64 decoding [4]. Do not use successful browser parsing as proof of this profile's conformance.

### Byte limit

After validating Base64 syntax, let `N` be the payload's ASCII character count and `P` its number of terminal padding characters:

```text
decodedByteLength = 3 × (N / 4) − P
```

For the empty payload, `N = P = 0`. The recognizer matches only when `decodedByteLength <= 1048576`.

This fixed limit is a proposed profile choice. Changing it changes the profile. A caller that cannot process an input within this profile's bounds must report an operational resource limit; it must not silently return a different classification while claiming the same profile. A caller may independently decline to preview a recognized value.

An implementation may reject a candidate early when its total string length exceeds **1,398,372 ASCII characters**: at most 268 header characters plus 1,398,104 Base64 characters fit this profile. That check is only an optimization; the exact decoded-byte calculation is still required.

## Required classification result

A match MUST return this descriptor shape:

```json
{
  "jsonType": "string",
  "format": "data-url",
  "metadata": {
    "declaredMediaType": "image/png",
    "encoding": "base64",
    "decodedByteLength": 68
  }
}
```

`declaredMediaType` is the ASCII-lowercase type and subtype joined by `/`. `encoding` is always `base64`. `decodedByteLength` is the exact integer calculated above. All three metadata properties are required for this extension's match result.

Metadata describes the declaration and encoding only. In particular:

```text
data:image/png;base64,SGVsbG8=
```

matches `data-url` with declared media type `image/png` and a five-byte payload. Those bytes spell `Hello`; they are not a PNG. The classifier nevertheless succeeds because it does not validate image contents. Image-rendering failure MUST NOT change that classification.

An empty `data:image/png;base64,` similarly matches with a zero-byte payload and cannot produce an image preview. On a recognizer miss, return the applicable standard descriptor without adding data-URL metadata.

## Optional image-preview pipeline

Automatic preview is **not part of this profile**. An application may separately enable a bounded raster preview with these requirements:

1. Allow only declared `image/png`, `image/jpeg`, and `image/webp` for this initial preview policy. Restrict the decoder to those formats; do not activate every installed format handler.
2. Apply the encoded and decoded byte limits before handing data to an image decoder.
3. Require the actual decoded format to match the declared format. A magic-byte match is a useful preliminary check, but does not establish a complete, decodable, or harmless image. MIME sniffing itself describes byte-pattern recognition [5].
4. Enforce width, height, total pixels, frame count, working memory, and processing-time limits. A proposed initial policy permits dimensions up to 4,096 per side, at most 4,194,304 pixels, and one frame. Reject animation for this initial policy, including animated PNG or WebP content.
5. Decode with a maintained image library in an appropriately bounded worker. Do not equate opening or identifying a file with loading its pixel data; these can be separate operations [7].
6. Produce a raster thumbnail for display, keeping the original field value intact. Treat extracted metadata as untrusted and exclude unneeded metadata from generated previews.

The example pixel and dimension limits are renderer-policy choices, not recognition rules or universal safety guarantees. Compressed-byte limits alone do not bound decoded image memory. Image-processing documentation also identifies CPU and memory risks from multiple frames and complex file structures [8].

SVG, HTML, PDF, audio, video, and other declared media types can still receive `data-url` classification. This proposal does not automatically render, execute, play, or navigate to them. In particular, do not place an arbitrary source in an `iframe`, `object`, HTML sink, or navigation target merely because inference matched.

SVG behavior depends on its rendering context: SVG used as an image has restricted processing, while SVG used as a document may have broader capabilities [6]. Excluding it from the initial raster preview policy avoids requiring every consumer to implement those context-specific decisions.

When preview is unavailable or refused, show escaped text or a nonexecuting attachment-style summary containing the declared media type and byte count. Keep the original value available for copying. Opening or downloading the payload must be a separate application action; the fallback MUST NOT automatically navigate to the data URL.

## Shared examples and limit boundaries

[The fixture file](../fixtures/data-url.json) contains 32 literal classification cases. It includes a complete PNG, a PNG signature without an image, a false image declaration, malformed and noncanonical Base64, unsupported envelope forms, and values delegated to the standard profile.

Large boundary inputs should be generated by each test adapter rather than stored in this repository:

1. Set `B = 1048576` and generate `B` zero bytes. Encode with canonical padded standard Base64 and prepend `data:application/octet-stream;base64,`. Expect `data-url` and `decodedByteLength = B`.
2. Repeat with `B + 1` zero bytes. Expect the standard fallback `longtext`, with no data-URL metadata.
3. These two Base64 payloads have the same encoded length, **1,398,104 characters**, so a length-only approximation cannot replace the decoded-byte formula.
4. Check source preservation independently: classification must not replace the input with decoded bytes, normalize header spelling, remove padding, or rewrite the declaration.

## Sources

The syntax restrictions, size limits, descriptor, and preview policy above are proposed JFI decisions. The references supply the underlying formats and implementation considerations.

1. [RFC 2397 — The data URL scheme](https://www.rfc-editor.org/rfc/rfc2397.html).
2. [RFC 4648 — Base16, Base32, and Base64 Data Encodings](https://www.rfc-editor.org/rfc/rfc4648.html), especially sections 3–4.
3. [RFC 6838 — Media Type Specifications and Registration Procedures](https://www.rfc-editor.org/rfc/rfc6838.html), section 4.2.
4. [WHATWG Fetch — Data URLs](https://fetch.spec.whatwg.org/#data-urls).
5. [WHATWG MIME Sniffing — Matching an image type pattern](https://mimesniff.spec.whatwg.org/#matching-an-image-type-pattern).
6. [SVG 2 — Processing modes](https://www.w3.org/TR/SVG2/conform.html#processing-modes).
7. [Pillow — Image module](https://pillow.readthedocs.io/en/stable/reference/Image.html), including image identification, loading, and decompression warnings.
8. [Pillow — Security](https://pillow.readthedocs.io/en/stable/handbook/security.html), especially denial of service and restricted decoding.
