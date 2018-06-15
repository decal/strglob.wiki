# strglob wiki

## Letter Ranges

> The letter ranges feature of strglob implements an ordered set of alphabetic 
> characters--either lowercase or uppercase.  Specifying a letter range is done 
> by surrounding the letters with square brackets and using a dash character as
> a separator.  Refer to the samples below for demonstrations of both cases. 

* * *

### Lowercase Example Inputs 

`[a-d]`<br />
`{a..d}`<br />
`{a..d..1}`<br />

* * *

### Lowercase Example Output

`a`<br />
`b`<br />
`c`<br />
`d`<br />

* * *

### Uppercase Example Inputs

`[E-H]`<br />
`{E..H}`<br />
`{E..H..1}`<br />

* * *

### Uppercase Example Output

`E`<br />
`F`<br />
`G`<br />
`H`<br />

* * *

