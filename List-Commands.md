**Below is information about list commands, their parameters, and the like.**

List commands create the array of simple queries and return array of objects in one page.

These commands use the simplest syntax, which is not mentioned in this documentation, because it is described directly with the command.

Square brackets denote a required parameter, parentheses - an omitted or "free" parameter.

## List Commands

In information-massive commands, support for the functionality of pages appears. They execute the simplest functionality of interacting with the API, although they make up a massive request that returns lists of objects, for example: releases of the repository, or its branches.

### `branch@array`

**Default View:** `branch@array [repos owner] [repos name] (page number)`.

**Task:** Getting a list of all branches in the specified repository.

**Available syntax:** repository's owner, repository's name, page's number.

**Arguments:**

1. The parameter under the name `[repos owner]` specifies the login of the owner (founder) of the required repository. This argument does not contain spaces or other characters prohibited by GitHub.

2. The parameter under the name `[repos name]` specifies the full name of the required repository. This argument does not contain spaces or other characters prohibited by GitHub.

3. The parameter under the name `(page number)` specifies the integer number of the required repository. This argument does not contain spaces or other characters prohibited by GitHub.

### `release@array`

**Default View:** `release@array [repos owner] [repos name] (page number)`.

**Task:** Getting a list of all releases in the specified repository.

**Available syntax:** repository's owner, repository's name, page's number.

**Arguments:**

1. The parameter under the name `[repos owner]` specifies the login of the owner (founder) of the required repository. This argument does not contain spaces or other characters prohibited by GitHub.

2. The parameter under the name `[repos name]` specifies the full name of the required repository. This argument does not contain spaces or other characters prohibited by GitHub.

3. The parameter under the name `(page number)` specifies the integer number of the required repository. This argument does not contain spaces or other characters prohibited by GitHub.
