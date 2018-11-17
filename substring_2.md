[Implementation](https://github.com/ChrisRzech/StringLib-ARM/blob/master/string/string_substring_2.s)
- Returns a string that is a substring of a string starting from an index to the end
- If the starting index is out of bounds of the string, overflow flag is set (``V-Flag = 1``) and ``NULL`` is returned

| Register | Pre-condition  | Post-condition |
| -------- | -------------- | -------------- |
| R0       | --             | Substring      |
| R1       | String         | --             |
| R2       | Starting index | --             |