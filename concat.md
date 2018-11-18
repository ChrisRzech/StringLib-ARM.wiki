[Implementation](https://github.com/ChrisRzech/StringLib-ARM/blob/master/string/string_concat.s)
- Concatenates a string at the end of another string

| Register | Pre-condition  | Post-condition  |
| -------- | -------------- | --------------- |
| R0       | --             | String A + B    |
| R1       | String A       | --              |
| R2       | String B       | --              |