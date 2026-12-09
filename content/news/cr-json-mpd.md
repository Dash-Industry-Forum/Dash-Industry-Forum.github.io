### DASH-IF announces Public Community Review for Candidate Specification: JSON Representation of DASH MPD

On December 9th, 2026, DASH-IF published the [DASH-IF Candidate Specification: JSON Representation of DASH MPD](https://dashif.org/dash-json-schema/) for community review.

JSON is the common data format of web and application platforms. Players and services already convert MPDs to JSON in their own ways, and the results are not interchangeable. The specification defines one representation that is derived from the MPD XML schema of ISO/IEC 23009-1 and can be converted to XML and back. The document comprises:
- the conversion of the MPD XML schema to a JSON Schema;
- the conversion of MPD documents between XML and JSON, including namespaces and extension content;
- a JSON form of MPD Patch documents;
- remote element loading with JSON responses.

The specification is available as [HTML](https://dashif.org/dash-json-schema/) and [PDF](https://dashif.org/dash-json-schema/dash-json.pdf). The version under review is frozen as [release v0.9-cr](https://github.com/Dash-Industry-Forum/dash-json-schema/releases/tag/v0.9-cr). JSON Schemas for the MPD and for MPD Patch, and reference tools for conversion and validation, are in the [project repository](https://github.com/Dash-Industry-Forum/dash-json-schema).

Implementers are invited to try the schemas and reference tools and to report their experience. Test vectors for the review are in preparation.

The community review is open until February 28th, 2027. Comments may be submitted through the [github](https://github.com/Dash-Industry-Forum/dash-json-schema/issues).
