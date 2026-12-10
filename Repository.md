The source code of *collectd* is organized in a *Git* repository.

## Location

The repository is hosted on GitHub:

<https://github.com/collectd/collectd>

To clone the repository use:

```
git clone https://github.com/collectd/collectd.git
```

### How to check out a specific branch

To check out a branch, for example `v5/main`, clone the repository first (see above), then “cd” into the newly created `collectd/` directory and switch to the branch:

```
git switch v5/main
```

To test a pull request before it is merged, fetch it by its number (here `1234`) and switch to it:

```
git fetch origin pull/1234/head:pr-1234
git switch pr-1234
```

For further documentation on *Git*, please refer to [the Git documentation](https://git-scm.com/doc).

## Organization

Development happens on the `main` branch. [Semantic Release](https://semantic-release.gitbook.io/) releases it automatically every week, on Mondays. The labels on the merged pull requests determine whether a release is a patch, minor or major release.

We no longer commit fixes to a version branch and then merge that branch into `main`. Instead, we may backport critical fixes to versions that many distributions ship, decided on a case-by-case basis. Backports are cherry-picked onto the version's branch, which is released separately on the same weekly schedule.

| Branch | Releases | Purpose |
| --- | --- | --- |
| `main` | `6.x` | collectd v6 development: new features and bug fixes. |
| `v5/main` | `5.13.x` | collectd v5 maintenance (bug fixes). This was the `main` branch before v6. |
| `collectd-5.12` | `5.12.x` | Critical fixes backported to 5.12, which many distributions ship. |
| `collectd-6.0` | none | The old v6 development branch. It is no longer used. |

### How `main` became v6

`main` was not force-pushed. `collectd-6.0` was merged into `main` keeping only the `collectd-6.0` tree, so the old v5 history is still part of `main`'s history. Existing clones can fast-forward: a plain `git pull` on `main` works without a reset, but you get v6. To stay on v5, switch to `v5/main`:

```
git fetch origin
git switch v5/main
```

## Automatic formatting

All C source and header files must be formatted with *clang-format*, using the configuration in the repository's [`.clang-format`](https://github.com/collectd/collectd/blob/main/.clang-format) file. Because the output of *clang-format* can change from version to version, the formatting produced by `contrib/format.sh` is authoritative. The script sends the files to a web service and replaces them with the formatted result:

```
contrib/format.sh src/example.c src/example.h
```

Running a local *clang-format* (`clang-format -i <file>`) picks up `.clang-format` automatically and usually gives the same result, but depending on its version the output may differ. Run `contrib/format.sh` before submitting a pull request.

### vim

If you're using *vim*, you can configure it to run a local *clang-format* on each save. As noted above, run `contrib/format.sh` before submitting:

```
  # ~/.vimrc
  set autoread
  autocmd BufWritePost *.c,*.cc,*.h !clang-format -i <afile>
```
