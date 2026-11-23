# RajISG

**Public trust infrastructure for the digital and AI era.**

RajISG develops technology, research and initiatives for digital trust.
RPCA and Transponder bring Content Credentials and image provenance
workflows to developers.

[Transponder](https://rajisg.com/provenance-pilot/) ·
[Developer API](https://pilot-api.rajisg.com/docs) ·
[Record registry](https://rajisg.com/records/) ·
[Company](https://rajisg.com)

![RajISG Transponder — Protect and Verify workspace](../assets/transponder.png)

## The workflow

Protect → signed image → Content Provenance Record → Verify → provenance recovery.

RPCA provides C2PA credential generation and validation. Neural Mark and
fingerprint matching provide continuity routes. The Content Provenance Record
brings the issued identity, credentials and recorded evidence together;
DIGITAL NUTRITIONAL LABEL remains its legacy record name.

## Official conformance

| RPCA product role | Specification | Listed minimum version | Conformance date |
|---|---|---|---|
| Validator | C2PA 2.2 | 1.7.0 | 16 July 2026 |
| Generator | C2PA 2.4 | 1.7.0 | 8 September 2026 |

These are product listings with specific format and capability scopes.
[Check the official C2PA list](https://spec.c2pa.org/conformance-explorer/).
Transponder is the interface; an individual result still reports its own
validity, trust and signature coverage. Recovering an original record does
not make the original signature cover a changed file.

## Build with RajISG

| Repository | Start here |
|---|---|
| [Provenance API](https://github.com/RajISG-BP/rajisg-provenance-api) | Python HTTPS client, API reference and partner integration |
| [Provenance Examples](https://github.com/RajISG-BP/provenance-examples) | Synthetic sample, workflow guide and recorded evidence |
| [Content Authenticity Validator](https://github.com/RajISG-BP/content-authenticity-validator) | Result meanings, format scope and interoperability notes |


Integration libraries and documentation are public-facing materials. The
Neural Mark and fingerprint engines, model weights and signing systems remain
proprietary and private. API access and licensing are arranged separately.

## Wider work and collaboration

Our work also spans [Research](https://rajisg.com/research),
[Studios](https://rajisg.com/studios) and
[Community](https://rajisg.com/community), alongside
[standards and institutional participation](https://rajisg.com/relations).
For developer feedback, support and collaboration: relations@rajisg.com.
