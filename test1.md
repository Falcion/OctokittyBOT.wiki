This group of commands uses one type of arguments: mandatory ones, which are enclosed in square brackets (`[]`) in the documentation.

### Introduction

Information commands do not differ in heavy data entry or format. These commands perform the functionality of information requests, which is why they are the simplest ones inside the bot. They look for information about such API objects as: repository, service user, commit, etc.

### Object: [Repository](https://docs.github.com/en/free-pro-team@latest/github/getting-started-with-github/github-glossary#repository)

This command displays detailed information about the specified repository, and displays the avatar of its owner. and also shows a hyperlink to the GitHub service.

**Using:** `repos@info [repos owner] [repos name]`

**Arguments:**

**1.** **Repository owner.** This argument contains the username of the repository owner, which is why it does not contain spaces or other extraneous characters.

**2.** **Repository name.** This argument contains the full name of the repository, which is why it does not contain spaces or other extraneous characters.

### Object: [Branch](https://docs.github.com/en/free-pro-team@latest/github/getting-started-with-github/github-glossary#branch)

This command displays all information about the repository branch.

**Using:** `branch@info [repos owner] [repos name] [branch name]`

**Arguments:**

**1.** **Repository owner.** This argument contains the username of the repository owner, which is why it does not contain spaces or other extraneous characters.

**2.** **Repository name.** This argument contains the full name of the repository, which is why it does not contain spaces or other extraneous characters.

**3.** **Branch name.** This argument contains name of the repository branch, which is why it does not contain spaces or other extraneous characters.

### Object: [Release](https://docs.github.com/en/free-pro-team@latest/github/getting-started-with-github/github-glossary#release)

This command displays all information about the repository release.

**Using:** `release@info [repos owner] [repos name] [release tag]`

**Arguments:**

**1.** **Repository owner.** This argument contains the username of the repository owner, which is why it does not contain spaces or other extraneous characters.

**2.** **Repository name.** This argument contains the full name of the repository, which is why it does not contain spaces or other extraneous characters.

**3.** **Release tag.** This argument contains tagname of the release, which is why it does not contain spaces or other extraneous characters.

### Object: [Issue](https://docs.github.com/en/free-pro-team@latest/github/getting-started-with-github/github-glossary#issue)

This command displays all information about the repository issue.

**Using:** `issue@info [repos owner] [repos name] [issue number]`

**Arguments:**

**1.** **Repository owner.** This argument contains the username of the repository owner, which is why it does not contain spaces or other extraneous characters.

**2.** **Repository name.** This argument contains the full name of the repository, which is why it does not contain spaces or other extraneous characters.

**3.** **Issue number.** This argument contains integer number of issue.

### Object: [Commit](https://docs.github.com/en/free-pro-team@latest/github/getting-started-with-github/github-glossary#commit)

This command displays all information about the repository commit.

**Using:** `commit@info [repos owner] [repos name] [commit ref]`

**Arguments:**

**1.** **Repository owner.** This argument contains the username of the repository owner, which is why it does not contain spaces or other extraneous characters.

**2.** **Repository name.** This argument contains the full name of the repository, which is why it does not contain spaces or other extraneous characters.

**3.** **Commit reference.** This argument contains commit reference (or SHA).

### Object: [User](https://docs.github.com/en/free-pro-team@latest/github/getting-started-with-github/github-glossary#user)

This command displays all information about the user, a link to him, and also shows his avatar.

**Using:** `user@info [user login]`

**Arguments:**

**1.** **User login.** This argument contains the login of GitHub user, which is why it does not contain spaces or other extraneous characters.

### Object: [Organization](https://docs.github.com/en/free-pro-team@latest/github/getting-started-with-github/github-glossary#organization)

This command displays all information about the organization, a link to it, and also shows its avatar.

**Using:** `org@info [org login]`

**Arguments:**

**1.** **Organization login.** This argument contains the login of GitHub organization, which is why it does not contain spaces or other extraneous characters.

### Object: [Pull Request](https://docs.github.com/en/free-pro-team@latest/github/getting-started-with-github/github-glossary#pull-request)

This command displays all information about the repository pull request.

**Using:** `pull@request [repos owner] [repos name] [pull request number]`

**Arguments:**

**1.** **Repository owner.** This argument contains the username of the repository owner, which is why it does not contain spaces or other extraneous characters.

**2.** **Repository name.** This argument contains the full name of the repository, which is why it does not contain spaces or other extraneous characters.

**3.** **Pull Request number.** This argument contains integer number of pull request.
