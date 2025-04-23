This page is intended for members of the [satijalab](https://github.com/satijalab) organization.

# Initial Setup

TK.

# Pull Requests

TK.

# Release Cycle

TK. (CI/CD, `main` always "production-ready", release when we choose, i.e., when enough features/fixes have merged or at a certain interval)

## Major & Minor releases

TK.

### Cut a new release branch

```bash
git fetch origin
git checkout -b release/{major.minor}
git push origin release/{major.minor}
```

### Start a new branch for final release prep

```bash
git checkout -b submit/{major.minor.version}
```

### Bump the version

TK.

### Finalize `news.md`

TK.

### Push & Open a PR against the release branch

```bash
git push origin submit/{major.minor.version}
```

### Build the package

TK.

### Submit package to ...

TK.

### Submit package to ...

TK.

### Update `cran-comments.md`

TK.

### Merge the PR

TK.

### Rebuild the package

TK.

### Submit to CRAN

TK.

## Patch Releases

TK.
