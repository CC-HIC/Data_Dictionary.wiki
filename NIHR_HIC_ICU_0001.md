## Full Name
Local Patient Administration System Number

## Abbreviated Name
PAS Number

## Detailed Description
The internal hospital identifier provided to patients. This differs between sites and so must be represented as a string value. If this has a checksum or other validation procedure, please supply this and we will incorporate this validation check centrally

## Features
| feature              | description |
|-------------------------|---------|---------|
| dimensionality | 1d |
| datatype | string |
| included in bundle | core |
| standardised ontology | [3005526][1] (LOINC) |

## Constraints
| constraint              | minimum | maximum |
|-------------------------|---------|---------|
| occurrences per patient | 1       | 1     |
| possible range          | NA       | NA     |

## Examples
N12345

808-444-523

L5401X

[1]:	http://athena.ohdsi.org/search-terms/terms/3005526