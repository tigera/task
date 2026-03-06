![Test](https://github.com/go-task/task/workflows/Test/badge.svg)
![GoReleaser](https://github.com/go-task/task/workflows/goreleaser/badge.svg)

# Task

Task is a task runner / build tool that aims to be simpler and easier to use
than, for example, [GNU Make](https://www.gnu.org/software/make/).

See [taskfile.dev](https://taskfile.dev) for documentation.

# To release

## To build and release with goreleaser:

### Local build only (no publish):

``` goreleaser build --snapshot --clean```

### Full release (build + push to GitHub Releases):


``` goreleaser release```

### Dry run (full release without publishing):

``` goreleaser release --snapshot --clean```

## For a real release, run the following:

- Tag a version:
``` git tag -a v2.9.0 -m "v2.9.0"```
- Push the tag:
``` git push origin v2.9.0```

### Run goreleaser with a GitHub token:

``` export GITHUB_TOKEN=your_token ```
``` goreleaser release --clean ```

This will build all arch/os combos, create archives, generate checksums, build the deb/rpm packages, and create a draft GitHub release (since draft: true is set in the config). You then manually publish the draft from the GitHub Releases page.


---

## Sponsors

[![Sponsors](https://opencollective.com/task/sponsors.svg?width=890)](https://opencollective.com/task)

## Backers

[![Backers](https://opencollective.com/task/backers.svg?width=890)](https://opencollective.com/task)

## Contributors

[![Contributors](https://opencollective.com/task/contributors.svg?width=890)](https://github.com/go-task/task/graphs/contributors)
