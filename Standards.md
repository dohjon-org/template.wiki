# Branch protection

* [require-pull-request-reviews-before-merging](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/defining-the-mergeability-of-pull-requests/about-protected-branches#require-pull-request-reviews-before-merging)


# Commit messages

## [Conventional Commits](https://www.conventionalcommits.org)

> A specification for adding human and machine readable meaning to commit messages

## [Why](https://www.conventionalcommits.org/en/v1.0.0/#why-use-conventional-commits)

* Automatically generating CHANGELOGs.
* Automatically determining a semantic version bump (based on the types of commits landed).
* Communicating the nature of changes to teammates, the public, and other stakeholders.
* Triggering build and publish processes.
* Making it easier for people to contribute to your projects, by allowing them to explore a more structured commit history.

## [Summary](https://www.conventionalcommits.org/en/v1.0.0/#summary)

The commit message should be structured as follows:

```
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

## [Additional](https://cbea.ms/git-commit/)

### Use the imperative mood in the subject line

A properly formed Git commit subject line should always be able to complete the following sentence:

**If applied, this commit will** _subject line_

Example:

**If applied, this commit will** `refactor subsystem X for readability`

**If applied, this commit will** `update getting started documentation`

**If applied, this commit will** `remove deprecated methods`

**If applied, this commit will** `release version 1.0.0`

**If applied, this commit will** `merge pull request #123 from user/branch`

### Limit the subject line to 50 characters
> Keeping subject lines at this length ensures that they are readable, and forces the author to think for a moment about the most concise way to explain what’s going on

### Capitalize the subject line

### Do not end the subject line with a period

### Wrap the body at 72 characters

### Use the body to explain what and why vs. how

## [Examples](https://www.conventionalcommits.org/en/v1.0.0/#examples)

Commit message with no body

```
docs: correct spelling of CHANGELOG
```

Commit message with scope

```
feat(lang): add polish language
```

Commit message with description and breaking change footer

```
feat: allow provided config object to extend other configs

BREAKING CHANGE: `extends` key in config file is now used for extending other config files
```

Commit message with both ! and BREAKING CHANGE footer

```
chore!: drop support for Node 6

BREAKING CHANGE: use JavaScript features not available in Node 6.
```



