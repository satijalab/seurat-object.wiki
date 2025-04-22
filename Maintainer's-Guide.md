Maintainers must be members of the [satijalab](https://github.com/satijalab) organization. This will give you write access to `seurat-object` repository. Thus, there's no need for the forking workflow described in the Contributor's Guide, as you can push feature/fix branches directly to the repository. 

# Release Cycle

## Major & Minor releases

TK.

### Cut a new release branch

```bash
git fetch origin
git checkout -b release/{major.minor}
git push origin release/{major.minor}
```

### Create a separate branch to prep the CRAN release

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
