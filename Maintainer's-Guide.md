This page is intended for members of the [satijalab](https://github.com/satijalab) organization.

# Initial Setup

Same as for contributors, except there's no need to fork your own copy of the repository. With write access, you should be able to push up new branches directly. 

# Pull Requests

One of the maintainer's main responsibilities is making sure that PRs are properly reviewed and merged. If a PR makes changes to the core package (i.e. any file _not_ listed in ``) then the version must be bumped. Always rebase onto `main` before merging a PR to keep the Git history linear (you can generally do this in the GitHub UI). 

# Release Cycle

Our release cycle follows a continuous delivery model backed by GitHub Actions. The `main` branch is always kept production‑ready, with automated checks running on every pull request & push. We cut releases when we decide there are sufficient new features and fixes merged, or on a regular schedule (e.g., quarterly). Each release goes through a dedicated branch and final preparation before publication, according to [GitLab Flow](https://docs.gitlab.co.jp/ee/topics/gitlab_flow.html#release-branches-with-gitlab-flow).

## Major & Minor releases

On demand, we create minor release branches only when preparing a CRAN release. Each branch is named `release/{MAJOR}.{MINOR}` (e.g. `release/5.3`) and is forked from `main` as late as possible to minimize maintenance.

Once a release branch is cut:

- Only serious bug fixes go into the branch (i.e., CRAN errors)
- Adopt an upstream-first policy: merge fixes into main first, then cherry-pick into the release branch to prevent regressions in future releases.
- After adding a fix to the stable branch, bump the patch version and create a corresponding Git tag (following Semantic Versioning).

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

Use the following template for your PR description:

```
Final updates before submitting `SeuratObject` v{MAJOR}.{MINOR}.{PATCH} to CRAN 🚀 

- [x] Bump version
- [x] Finalize changelog
- [ ] [Reverse Dependency Checks](https://github.com/satijalab/seurat-object/actions/workflows/reverse_dependency_checks.yaml)
- [ ] [win-builder](https://win-builder.r-project.org/) (R-release, R-devel, R-oldrel)
- [ ] [macOS builder](https://mac.r-project.org/macbuilder/submit.html) (R-release, R-devel)
- [ ] Update CRAN comments
```

### Run [Reverse Dependency Checks](https://github.com/satijalab/seurat-object/actions/workflows/reverse_dependency_checks.yaml)

TK.

### Build the package

Use the `satijalab/seurat-ci:latest` Docker image for a reproducible environment:

```bash
docker pull satijalab/seurat-ci:latest
docker run --rm -it -v .:/seurat-object satijalab/seurat-ci:latest bash
```

From inside the container:

```bash
cd seurat/
installDeps.r -s
R CMD build .
```

### Submit package to the [win-builder](https://win-builder.r-project.org/) (R-release, R-devel, R-oldrel)

TK.

### Submit package to the [macOS builder](https://mac.r-project.org/macbuilder/submit.html) (R-release, R-devel)

TK.

### Update `cran-comments.md`

TK.

### Merge the PR

TK.

### Rebuild the package

TK.

### Submit to CRAN

TK.
