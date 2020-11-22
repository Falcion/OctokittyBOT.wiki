Stagnum supports almost the entire filter functionality provided by the GitHub service. Therefore, for each type of filters and their use in different commands, separate groups are allocated.

## Syntax Lint

Command filters are strongly typed, if one filter is entered incorrectly, the bot application will return an error code.

1. After specifying a tag or filter name, be sure to specify a colon (`:`), which indicates that the value is next, after the colon there must be a required space to separate the tag and the argument to preserve the readability of the command and simplify its reading.

2. After specifying the filter value, you must write a comma (`,`), without an extra space, which will indicate that this element of the filter array is complete.

3. When specifying filters that follow the first, it is recommended to specify a space, although the program will automatically place them, this will slow down the speed of creating a request.

## Syntax Types

The names or tags of the filters will be listed in the articles along with examples of their use. Additional comments to the same filters can be found there.