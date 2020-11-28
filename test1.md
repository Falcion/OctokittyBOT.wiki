This group of commands uses two type of arguments: mandatory, which are enclosed in square brackets (`[]`).

### Introduction

Search commands support a filter system, which makes them difficult to use. They include some of the array commands due to the fact that some of them use filters to highlight API objects. These commands also support a paging system, for the same reason as array commands.

### Object: [Issue](https://docs.github.com/en/free-pro-team@latest/github/getting-started-with-github/github-glossary#issue)

This command displays a list of repository issues that were filtered by special dynamic array. Each list item is accompanied by the issue number, as well as the title of the issue.

**Using:** `issue-array [repos owner] [repos name] [page number] [filters]`

**Arguments:**

**1.** **Repository owner.** This argument contains the username of the repository owner, which is why it does not contain spaces or other extraneous characters.

**2.** **Repository name.** This argument contains the full name of the repository, which is why it does not contain spaces or other extraneous characters.

**3.** **Filters.** This command accepts filters such as: Issue Filter, Issue's Creator, Issue's Mentioned, Issue's Assignee, Issue's Milestone.

### Object: [Commit](https://docs.github.com/en/free-pro-team@latest/github/getting-started-with-github/github-glossary#commit)

This command displays a list of repository commits that were filtered by special dynamic array. Each list item is accompanied by the commit SHA.

**Using:** `commit-array [repos owner] [repos name] [page number] [filters]`

**Arguments:**

**1.** **Repository owner.** This argument contains the username of the repository owner, which is why it does not contain spaces or other extraneous characters.

**2.** **Repository name.** This argument contains the full name of the repository, which is why it does not contain spaces or other extraneous characters.

**3.** **Filters.** This command accepts filters such as: Until Date, Since Date, Commit's Author, Commit's Path, Commit's SHA.

### Object: [User](https://docs.github.com/en/free-pro-team@latest/github/getting-started-with-github/github-glossary#user)

This command finds a users of GitHub that were filtered by special dynamic array. Each list item is a accompanied by the user's login.

**Using:** `user-find [page number] [filters]`

**Arguments:**

**1.** **Filters.** This command accepts filters such as: Followers (Count) Range, Repositories (Count) Range, Creation Date, Language of Any Repository, Account Type, User's Location, Username, User's Email, User's Fullname.

### Object: [Repository](https://docs.github.com/en/free-pro-team@latest/github/getting-started-with-github/github-glossary#repository)

This command finds a repositories of GitHub that were filtered by special dynamic array. Each list item is a accompanied by the user's login.

**Using:** `repos-find [page number] [filters]`

**Arguments:**

**1.** **Filters.** This command accepts filters such as: Stars (Count) Range, Size (Kilobytes) Range, Forks (Count) Range, Fork Quilifier, Language of Repository, Creation Date, Period of Updates, Repository's Name, Repository's Owner, README and Description boolean.

### Object: [Code](https://docs.github.com/en?github-docs-dotcom-en%5Bquery%5D=code)

This command finds a codes of GitHub that were filtered by special dynamic array. Each list item is a accompanied by the user's login.

**Using:** `code-find [page number] [filters]`

**Arguments:**

**1.** **Filters.** This command accepts filters such as: Filename, Path, Repository's Owner, Repository's Name, Language of Code, Include Forks or Not, File Size (bytes).