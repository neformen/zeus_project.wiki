# Branches
`master` - to be the main branch where the source code  always reflects a _production-ready state_.
`develop` - to be the main branch where the source code always reflects a _state with the latest delivered development changes_.

Avoid push changes directly into branches. Use **pull request** for pushing any changes into `develop` branch.

# Branch naming convention

* Feature branches

    `feature/feature-name`

* Bug branches

    `bug/bug-name`

* Release branches

    `release-*`

# Git message convention
For better understanding your work, please use next message convention.

*part_of_code*: *several_words_about_work*

**Example**

FE: add header component

BE: create users API