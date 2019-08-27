# Defaults

Each preference has a default value in case the preference is not present when calling the getter.
Esperandro provides implicit defaults when no other default is defined. These are:

|Type|Default value|
|---|---:|
|int | -1|
|long | -1l|
|float | -1.0f|
|char | 0|
|boolean | false|
|String | "" (empty String)|
|Set\<String\> | null|

## Defining default Values

