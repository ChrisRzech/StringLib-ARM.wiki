[Implementation](https://github.com/ChrisRzech/StringLib-ARM/blob/master/string/string_lastIndexOf_3.s)
- Returns the index of the last occurrence of a specified substring
- If the requested substring is not found within the string, overflow flag is set (``V-Flag = 1``) and ``\0`` is returned

| Register | Pre-condition | Post-condition |
| -------- | ------------- | -------------- |
| R0       | --            | Index          |
| R1       | String        | --             |
| R2       | Substring     | --             |