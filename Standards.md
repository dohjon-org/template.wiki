# Standards


## Commit messages

### [Conventional Commits](https://www.conventionalcommits.org)

> A specification for adding human and machine readable meaning to commit messages

### [Why](https://www.conventionalcommits.org/en/v1.0.0/#why-use-conventional-commits)

* Automatically generating CHANGELOGs.
* Automatically determining a semantic version bump (based on the types of commits landed).
* Communicating the nature of changes to teammates, the public, and other stakeholders.
* Triggering build and publish processes.
* Making it easier for people to contribute to your projects, by allowing them to explore a more structured commit history.

### [Summary](https://www.conventionalcommits.org/en/v1.0.0/#summary)

The commit message should be structured as follows:

```
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

### [Examples](https://www.conventionalcommits.org/en/v1.0.0/#examples)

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
