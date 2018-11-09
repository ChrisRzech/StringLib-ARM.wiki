[Implementation](https://github.com/ChrisRzech/StringLib-ARM/blob/master/string/string_charAt.s)
- Returns a character at a given index
- If the requested index is larger than the string length, overflow flag is set (``V-Flag = 1``) and ``\0`` is returned

| Register | Pre-condition | Post-condition |
| -------- | ------------- | -------------- |
| R0       | --            | Character      |
| R1       | String        | --             |
| R2       | Index         | --             |
