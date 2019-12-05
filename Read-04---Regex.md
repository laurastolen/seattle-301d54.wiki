## Regex
* _Regex_ is an abbreviation for 'regular expression', and it's used for extracting information from text by searching for matches to a specific sequence or pattern of characters
* this kind of tool is available in nearly all programming languages
### Syntax
* the caret (`^`) will match any string that starts with an indicated character or characters
* the dollar sign will match any string that ends with an indicated character or word
* without any `^` or `$`, you can match any string that has a specified word in it, anywhere, by just specifying that word
* using text enclosed by a caret and dollar sign (as an example, `^polar bear$`) would match that exact string
### Qualifiers
* `abc*` would match ab whether it's followed by zero or more c's
*`abc+` would match ab whether it's followed by any number of c's (greater than zero)
*`abc?` would match ab followed by only zero or one c
* there are many more qualifiers to use to search for certain patterns or occurrences of characters
### Further Topics
* a regex has its search pattern defined between two slashes, for example `/abc+/`
* We can then add a **flag** with several possible values:
    * **g** (global) - doesn't return after first match. Restarts next searches at the end of the previous match
    * **m** (multi-line) - the caret and dollar sign with match the start and ending of a line, as opposed to the whole string
    * **i** (insensitive) - the entire expression becomes case-insensitive
* application of regex is wide:
    * used for data validation, eg checking if a type of string is formed correctly
    * data scraping, eg finding on a page all sets of words in a certain order
    * data transformation or 'wrangling'
    * string/character replacement, and more



Attribution: 'Regex tutorial -- A quick cheatsheet by examples' by Jonny Fox https://medium.com/factory-mind/regex-tutorial-a-simple-cheatsheet-by-examples-649dc1c3f285 