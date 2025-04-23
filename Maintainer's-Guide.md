This page is intended for members of the [satijalab](https://github.com/satijalab) organization.

# Initial Setup

Same as for contributors, except there's no need to fork your own copy of the repository. With write access, you should be able to push up new branches directly. 

# Pull Requests

One of the maintainer's main responsibilities is making sure that PRs are properly reviewed and merged. If a PR makes changes to the core package (i.e. any file _not_ listed in ``) then the version must be bumped. Always rebase onto `main` before merging a PR to keep the Git history linear (you can generally do this in the GitHub UI). 

# Release Cycle

Our release cycle follows a continuous delivery model backed by GitHub Actions. The main branch is always kept production‑ready, with automated tests and builds running on every push. We cut releases when we decide there are sufficient new features and fixes merged, or on a regular schedule (e.g., quarterly). Each release goes through a dedicated branch and final preparation before publication.

## Major & Minor releases

On demand, we create minor release branches only when preparing software for external release. Each branch is named `release/{MAJOR}.{MINOR}` (e.g. `release/5.3`) and is forked from `main` as late as possible to minimize maintenance.

Once a release branch is cut:

- Only serious bug fixes go into the branch (i.e., CRAN errors)
- Adopt an upstream-first policy: merge fixes into main first, then cherry-pick into the release branch to prevent regressions in future releases.
- After adding a fix to the stable branch, bump the patch version and create a corresponding Git tag (following Semantic Versioning).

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
