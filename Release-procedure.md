Steps involved in issuing a new release of CNVkit.

## Verify all tests pass

Unit tests should be passing on GHA. Locally run the same unit tests tests and the shell pipeline (which is not on GHA):

    make test
    cd test && make all

## Write release notes

- Do `git log <previous-version>...HEAD > changelog.txt` to list all commit messages since the last release. Brew a cup of tea and edit these for human consumption (as Markdown). The commit messages mention relevant issue and pull request numbers; keep these, and check those conversations for details if anything is unclear. Thank all contributors by GitHub username.

- Ensure the Sphinx documentation (`doc/`) includes all new changes. Use `git grep` to find all instances of specific commands/options/things. Update nearby documentation as needed.


### In `cnvlib/_version.py`, remove the `.dev0` suffix from the version number

Commit.

### Tag the last commit with the stable version number

Use the edited, summarized changelog as the commit message.

    $ git tag <version> -aF <changelog.md>

Push, including tags.

    $ git push --tags

GitHub Actions will recognize the new tag, build a docker container image for it, and upload it to Docker Hub automatically.

### Build a Python package for PyPI

This produces both source-only and prebuilt-wheel assets and uploads them to PyPI:

    $ make build
    $ make upload-pypi

### Promote the tag to a release in GitHub

That's here: https://github.com/etal/cnvkit/tags

Release notes should populate from the tag message. Confirm content and formatting.

### Bump the version number in `cnvlib/_version.py`

To the next point release, plus the development suffix: `<version +1>.dev0`

Commit and push.
