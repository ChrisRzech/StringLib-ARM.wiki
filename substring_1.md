[Implementation](https://github.com/ChrisRzech/StringLib-ARM/blob/master/string/string_substring_1.s)
- Returns a string that is a substring of a string between two indexes
- If the starting index is greater than ending index or starting/ending index is greater than the max index of the string, overflow flag is set (``V-Flag = 1``) and ``NULL`` is returned

| Register | Pre-condition  | Post-condition |
| -------- | -------------- | -------------- |
| R0       | --             | Substring      |
| R1       | String         | --             |
| R2       | Starting index | --             |
| R3       | Ending index   | --             |