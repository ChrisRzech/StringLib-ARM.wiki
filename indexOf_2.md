[Implementation](https://github.com/ChrisRzech/StringLib-ARM/blob/master/string/string_indexOf_2.s)
- Returns the index of the first occurrence of a specified character starting at a given index
- If the requested character is not found within the string, overflow flag is set (``V-Flag = 1``) and -1 is returned

| Register | Pre-condition  | Post-condition |
| -------- | -------------- | -------------- |
| R0       | --             | Index          |
| R1       | String         | --             |
| R2       | Character      | --             |
| R3       | Starting index | --             |