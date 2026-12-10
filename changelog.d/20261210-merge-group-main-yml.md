### Changed

- The `build` and `test` checks of `.github/workflows/main.yml` also run in a merge queue, so a queue that
  requires them can merge, while its `publish` job still runs only on a release
  ([NCodeGroup/project-template#1141](https://github.com/NCodeGroup/project-template/issues/1141)).
