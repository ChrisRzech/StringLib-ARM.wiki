***Note 0**: The following functions must be preceded with a ``string_`` when used.*

***Note 1**: ``Rx`` is a register, where ``x`` is the register number.*

***Note 2**: When passing a string, the value in the register is the address in memory.*

***Note 3**: A ``--`` in the pre-condition column means that the register has no effect on the function. A ``--`` in the post-condition column means that the register value keeps its pre-condition value.*

***
### charAt
- Returns a character at a given index
- If the requested index is larger than the string length, overflow flag is set (``V-Flag = 1``) and ``\0`` is returned

| Register | Pre-condition | Post-condition |
| -------- | ------------- | -------------- |
| R0       | --            | Character      |
| R1       | String        | --             |
| R2       | Index         | --             |
***

***
### concat
- Concatenates a string at the end of another string

| Register | Pre-condition    | Post-condition      |
| -------- | ---------------- | ------------------- |
| R1       | String to add to | Concatenated string |
| R2       | String to add    | --                  |
***

***
### copy
- Creates a new string that is identical to the input string

| Register | Pre-condition | Post-condition |
| -------- | ------------- | -------------- |
| R0       | --            | New string     |
| R1       | String        | --             |
***

***
### endsWith
- Checks whether a string contains a substring that is equal to another string at the end

| Register | Pre-condition | Post-condition |
| -------- | ------------- | -------------- |
| R0       | --            | Boolean        |
| R1       | String        | --             |
| R2       | Substring     | --             |
***

***
### equals
- Checks whether a string is equal to another string
- Case-sensitive

| Register | Pre-condition | Post-condition |
| -------- | ------------- | -------------- |
| R0       | --            | Boolean        |
| R1       | String A      | --             |
| R2       | String B      | --             |
***

***
### equalsIgnoreCase
- Checks whether a string is equal to another string
- Not case-sensitive

| Register | Pre-condition | Post-condition |
| -------- | ------------- | -------------- |
| R0       | --            | Boolean        |
| R1       | String A      | --             |
| R2       | String B      | --             |
***

***
### indexOf_1
- Returns the index of the first occurrence of a specified character

| Register | Pre-condition | Post-condition |
| -------- | ------------- | -------------- |
| R0       | --            | Index          |
| R1       | String        | --             |
| R2       | Character     | --             |
***

***
### indexOf_2
- Returns the index of the first occurrence of a specified character starting at a given index

| Register | Pre-condition  | Post-condition |
| -------- | -------------- | -------------- |
| R0       | --             | Index          |
| R1       | String         | --             |
| R2       | Character      | --             |
| R3       | Starting index | --             |
***

***
### indexOf_3
- Returns the index of the first occurrence of a specified substring

| Register | Pre-condition | Post-condition |
| -------- | ------------- | -------------- |
| R0       | --            | Index          |
| R1       | String        | --             |
| R2       | Substring     | --             |
***

***
### lastIndexOf_1
- Returns the index of the last occurrence of a specified character

| Register | Pre-condition | Post-condition |
| -------- | ------------- | -------------- |
| R0       | --            | Index          |
| R1       | String        | --             |
| R2       | Character     | --             |
***

***
### lastIndexOf_2
- Returns the index of the last occurrence of a specified character starting at a given index

| Register | Pre-condition  | Post-condition |
| -------- | -------------- | -------------- |
| R0       | --             | Index          |
| R1       | String         | --             |
| R2       | Character      | --             |
| R3       | Starting index | --             |
***


***
### lastIndexOf_3
- Returns the index of the last occurrence of a specified substring

| Register | Pre-condition | Post-condition |
| -------- | ------------- | -------------- |
| R0       | --            | Index          |
| R1       | String        | --             |
| R2       | Substring     | --             |
***

***
### length
- Returns the amount of characters in the string

| Register | Pre-condition | Post-condition |
| -------- | ------------- | -------------- |
| R0       | --            | Length         |
| R1       | String        | --             |
***

***
### print
- Prints a string until a null terminator ``\0`` is reached

| Register | Pre-condition | Post-condition |
| -------- | ------------- | -------------- |
| R1       | String        | --             |
***

***
### replace
- Replaces all occurrences of a character with a new character

| Register | Pre-condition | Post-condition |
| -------- | ------------- | -------------- |
| R1       | String        | New string     |
| R2       | Old character | --             |
| R3       | New character | --             |
***

***
### startsWith_1
- Checks if a string starts with a given substring

| Register | Pre-condition | Post-condition |
| -------- | ------------- | -------------- |
| R0       | --            | Boolean        |
| R1       | String        | --             |
| R2       | Substring     | --             |
***

***
### startsWith_2
- Checks if a string starts with a given substring starting at a given index

| Register | Pre-condition  | Post-condition |
| -------- | -------------- | -------------- |
| R0       | --             | Boolean        |
| R1       | String         | --             |
| R2       | Substring      | --             |
| R3       | Starting index | --             |
***

***
### substring_1
- Returns a string that is a substring of a string between two indexes

| Register | Pre-condition  | Post-condition |
| -------- | -------------- | -------------- |
| R0       | --             | Substring      |
| R1       | String         | --             |
| R2       | Starting index | --             |
| R3       | Ending index   | --             |
***

***
### toLowerCase
- Overwrites the given string with a lowercase version

| Register | Pre-condition | Post-condition    |
| -------- | ------------- | ----------------- |
| R1       | String        | Lowercased string |
***

***
### toUpperCase
- Overwrites the given string with an uppercase version

| Register | Pre-condition | Post-condition    |
| -------- | ------------- | ----------------- |
| R1       | String        | Uppercased string |
***
