**Below is information about information commands, their parameters, and the like.**

Information commands create the simplest queries and are also the simplest element of the Stratum bot.

These commands use the simplest syntax, which is not mentioned in this documentation, because it is described directly with the command.

Square brackets denote a required parameter, parentheses - an omitted or "free" parameter.

## Information Commands

### `repos@info`

**Default View:** `repos@info [repos owner] [repos name]`.

**Task:** Getting basic information about a given repository.

**Available syntax:** repository's owner, repository's name.

**Arguments:**

1. The parameter under the name `[repos owner]` specifies the login of the owner (founder) of the required repository. This argument does not contain spaces or other characters prohibited by GitHub.

2. The parameter under the name `[repos name]` specifies the full name of the required repository. This argument does not contain spaces or other characters prohibited by GitHub.

### `branch@info`

**Default View:** `branch@info [repos owner] [repos name] [branch name]`.

**Task:** Getting basic information about a given branch from specified repository.

**Available syntax:** repository's owner, repository's name, branch's name.

**Arguments:**

1. The parameter under the name `[repos owner]` specifies the login of the owner (founder) of the required repository. This argument does not contain spaces or other characters prohibited by GitHub.

2. The parameter under the name `[repos name]` specifies the full name of the required repository. This argument does not contain spaces or other characters prohibited by GitHub.

3. The parameter under the name `[branch name]` specifies the full name of the repository's branch. This argument does not contain spaces or other characters prohibited by GitHub.

### `release@info`

**Default View:** `release@info [repos owner] [repos name] [release tag]`.

**Task:** Getting basic information about a given release from specified repository.

**Available syntax:** repository's owner, repository's name, release's tagname.

**Arguments:**

1. The parameter under the name `[repos owner]` specifies the login of the owner (founder) of the required repository. This argument does not contain spaces or other characters prohibited by GitHub.

2. The parameter under the name `[repos name]` specifies the full name of the required repository. This argument does not contain spaces or other characters prohibited by GitHub.

3. The parameter under the name `[release tag]` specifies the tag of the repository's release. This argument does not contain spaces or other characters prohibited by GitHub.

### `issue@info`

**Default View:** `issue@info [repos owner] [repos name] [issue number]`.

**Task:** Getting basic information about a given issue from specified repository.

**Available syntax:** repository's owner, repository's name, issue's number.

**Arguments:**

1. The parameter under the name `[repos owner]` specifies the login of the owner (founder) of the required repository. This argument does not contain spaces or other characters prohibited by GitHub.

2. The parameter under the name `[repos name]` specifies the full name of the required repository. This argument does not contain spaces or other characters prohibited by GitHub.

3. The parameter under the name `[issue number]` specifies the number of the repository's issue. This argument does not contain spaces or other characters prohibited by GitHub.

### `commit@info`

**Default View:** `commit@info [repos owner] [repos name] [commit ref]`.

**Task:** Getting basic information about a given commit from specified repository.

**Available syntax:** repository's owner, repository's name, repository's owner, repository's name, commit's SHA (reference).

**Arguments:**

1. The parameter under the name `[repos owner]` specifies the login of the owner (founder) of the required repository. This argument does not contain spaces or other characters prohibited by GitHub.

2. The parameter under the name `[repos name]` specifies the full name of the required repository. This argument does not contain spaces or other characters prohibited by GitHub.

3. The parameter under the name `[commit ref]` specifies the SHA-code (or reference) of the repository's commit. This argument does not contain spaces or other characters prohibited by GitHub.

### `user@info`

**Default View:** `user@info [login]`.

**Task:** Getting basic information about a given user.

**Available syntax:** user's login.

**Arguments:**

1. The parameter under the name `[login]` specifies the login of the GitHub user. This argument does not contain spaces or other characters prohibited by GitHub.

### `org@info`

**Default View:** `org@info [login]`.

**Task:** Getting basic information about a given organization.

**Available syntax:** organization's login.

**Arguments:**

1. The parameter under the name `[login]` specifies the login of the GitHub organization. This argument does not contain spaces or other characters prohibited by GitHub.

### `pull@request`

**Default View:** `pull@request [repos owner] [repos name] [pull request number]`.

**Task:** Getting basic information about a given pull request.

**Available syntax:** repository's owner, repository's name, pull request's number.

**Arguments:**

1. The parameter under the name `[repos owner]` specifies the login of the owner (founder) of the required repository. This argument does not contain spaces or other characters prohibited by GitHub.

2. The parameter under the name `[repos name]` specifies the full name of the required repository. This argument does not contain spaces or other characters prohibited by GitHub.

3. The parameter under the name `[pull request number]` specifies the number of the repository's pull request. This argument does not contain spaces or other characters prohibited by GitHub.
