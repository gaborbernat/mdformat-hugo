# Changelog

<!-- towncrier release notes start -->

<a name="release-0-3-7"></a>

## 0.3.7 (2026-12-14)

<a name="release-0-3-7-performance"></a>

### Performance

- Reduce Python 3.15 plugin import time and memory use by deferring unused imports
  ([#81](https://github.com/gaborbernat/mdformat-hugo/pull/81)) by [@gaborbernat](https://github.com/gaborbernat).

<a name="release-0-3-7-packaging"></a>

### Packaging

- Distribution packagers can set `PYTHON_SBOM_DISABLE=1` to build wheels without installing `python-sbom`
  ([#96](https://github.com/gaborbernat/mdformat-hugo/pull/96)) by [@gaborbernat](https://github.com/gaborbernat).

<a name="release-0-3-6"></a>

## 0.3.6 (2026-11-18)

<a name="release-0-3-6-packaging"></a>

### Packaging

- Every wheel now carries a [PEP 770](https://peps.python.org/pep-0770/) CycloneDX SBOM in its `.dist-info/sboms`
  directory, written at build time by [python-sbom](https://github.com/tox-dev/python-sbom)
  ([#71](https://github.com/gaborbernat/mdformat-hugo/pull/71)) by [@gaborbernat](https://github.com/gaborbernat).

<a name="release-0-3-5"></a>

## 0.3.5 (2026-11-04)

<a name="release-0-3-4"></a>

## 0.3.4 (2026-10-27)

<a name="release-0-3-4-fixed"></a>

### Fixed

- Make the changelog and contributing links on PyPI open their repository files
  ([#44](https://github.com/gaborbernat/mdformat-hugo/pull/44)) by [@gaborbernat](https://github.com/gaborbernat).

<a name="release-0-3-3"></a>

## 0.3.3 (2026-10-19)

<a name="release-0-3-3-documentation"></a> <a name="release-0-3-3-packaging"></a>

### Packaging

- Render GitHub release notes with category headings, contributor credits, and comparison links
  ([#42](https://github.com/gaborbernat/mdformat-hugo/pull/42)) by [@gaborbernat](https://github.com/gaborbernat).

<a name="release-0-3-2"></a>

## 0.3.2 (2026-10-19)

<a name="release-0-3-2-documentation"></a> <a name="release-0-3-2-packaging"></a>

### Packaging

- Publish a GitHub Release alongside each PyPI release, with notes and a comparison to the previous version
  ([#41](https://github.com/gaborbernat/mdformat-hugo/pull/41)) by [@gaborbernat](https://github.com/gaborbernat).

<a name="release-0-3-1"></a>

<a name="release-0-3-1-documentation"></a>

## 0.3.1 (2026-10-18)

<a name="release-0-3-0"></a>

## 0.3.0 (2026-07-27)

<a name="release-0-3-0-added"></a>

### Added

- Preserve alert titles in callouts ([#25](https://github.com/gaborbernat/mdformat-hugo/pull/25)) by
  [@KyleKing](https://github.com/KyleKing).

<a name="release-0-2-0"></a>

## 0.2.0 (2026-07-20)

<a name="release-0-2-0-changes"></a> <a name="release-0-2-0-added"></a>

### Added

- Add Python 3.15 support ([#22](https://github.com/gaborbernat/mdformat-hugo/pull/22)) by
  [@gaborbernat](https://github.com/gaborbernat).

<a name="release-0-1-0"></a>

## 0.1.0 (2026-02-13)

<a name="release-0-1-0-added"></a>

### Added

- Add Hugo-flavored Markdown support ([#1](https://github.com/gaborbernat/mdformat-hugo/pull/1)) by
  [@gaborbernat](https://github.com/gaborbernat).
