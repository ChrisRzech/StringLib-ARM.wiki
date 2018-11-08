### indexOf_3
- Returns the index of the first occurrence of a specified substring
- If the requested substring is not found within the string, overflow flag is set (``V-Flag = 1``) and 0 is returned

| Register | Pre-condition | Post-condition |
| -------- | ------------- | -------------- |
| R0       | --            | Index          |
| R1       | String        | --             |
| R2       | Substring     | --             |