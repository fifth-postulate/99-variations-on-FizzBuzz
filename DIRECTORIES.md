# Directories
In this document we explain the various directories found in the repository and their purpose.

## Overview
These are the top-level directories that are present in a freshly minted workshop repository.

```
.
├── docs
├── presentation
├── resources
└── workshop
```

### `docs`
GitHub allows certain directories or branches to be [publicly hosted][github:pages].
We use the `docs` directory for this.

It will be populated with the workshop files via Make.

### `presentation`
This directory holds the versioned presentations.

The Make process will copy the presentations into the `docs` directory.

### `resources`
The `resources` directory contains a `public` directory which get copied to the `docs` directory via Make.

There is also a `material` directory, which gets bundled with the archive that can be distributed during a workshop.

### `workshop`
The sources for the [mdBook][mdbook] that guides participants through the workshop.

## Generated
When running `make`, the toplevel directories are

```
.
├── build
├── docs
├── presentation
├── public
├── resources
└── workshop
```

The generated directories are `build` and `public`. These are intermediate staged in the build proces.

### `build`
It is this directory that gets archived into the `workshop-material.tar.gz`

### `public`
This directory will be copied into the docs directory under the location `docs/workshop`.

[github:pages]: https://docs.github.com/en/pages
[mdbook]: https://github.com/rust-lang/mdBook
