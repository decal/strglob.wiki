# strglob wiki

## Character Classes

> The character classes feature of strglob implements an ordered set of bytes.
> Specifying a character class is done by surrounding string with colons and 
> square brackets.  Refer to the sample below for a demonstration of the `[:digit:]`
> character class which encapsulates the characters `0` through `9`.  A list of
> all available character classes follows:

<details><summary><code>[:alnum:]</code></summary><p><code>a</code><br /><code>b</code><br /><code>c</code><br /><code>d</code><br /><code>e</code><br /><code>0</code><br /></p></details>
* `[:alpha:]`
* `[:ascii:]`
* `[:blank:]`
* `[:cntrl:]`
* `[:digit:]`
* `[:graph:]`
* `[:punct:]`
* `[:lower:]`
* `[:upper:]`
* `[:print:]`
* `[:space:]`
* `[:symbol:]`
* `[:xdigit:]`
* `[:word:]`

* * *

### Example Input 

`[:digit:]`

* * *

### Example Output

`0`<br />
`1`<br />
`2`<br />
`3`<br />
`4`<br />
`5`<br />
`6`<br />
`7`<br />
`8`<br />
`9`<br />

* * *

