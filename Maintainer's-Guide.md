This page is intended for members of the [satijalab](https://github.com/satijalab) organization.

# Initial Setup

TK.

# Release Cycle

## Major & Minor releases

TK.

### Cut a new release branch

```bash
git fetch origin
git checkout -b release/{major.minor}
git push origin release/{major.minor}
```

### Prepare the package in a separate branch

```bash
git checkout -b submit/{major.minor.version}
```

### Bump the version

TK.

#### Finalize the NEWS

TK.

### Push & Open a PR

```bash
git push origin submit/{major.minor.version}
```
