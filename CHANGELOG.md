# Changelog

<!-- towncrier release notes start -->

<a name="release-1-0-5"></a>

## 1.0.5 (2026-12-15)

<a name="release-1-0-5-performance"></a>

### Performance

- Reduce Python 3.15 plugin import time and memory use by deferring unused imports
  ([#74](https://github.com/tox-dev/mdformat-zola/pull/74)) by [@gaborbernat](https://github.com/gaborbernat).

<a name="release-1-0-5-packaging"></a>

### Packaging

- Distribution packagers can set `PYTHON_SBOM_DISABLE=1` to build wheels without installing `python-sbom`
  ([#89](https://github.com/tox-dev/mdformat-zola/pull/89)) by [@gaborbernat](https://github.com/gaborbernat).

<a name="release-1-0-4"></a>

## 1.0.4 (2026-11-18)

<a name="release-1-0-4-packaging"></a>

### Packaging

- Every wheel now carries a [PEP 770](https://peps.python.org/pep-0770/) CycloneDX SBOM in its `.dist-info/sboms`
  directory, written at build time by [python-sbom](https://github.com/tox-dev/python-sbom)
  ([#63](https://github.com/tox-dev/mdformat-zola/pull/63)) by [@gaborbernat](https://github.com/gaborbernat).

<a name="release-1-0-3"></a>

## 1.0.3 (2026-11-04)

<a name="release-1-0-2"></a>

## 1.0.2 (2026-10-27)

<a name="release-1-0-2-fixed"></a>

### Fixed

- Fix repository links in the PyPI project description ([#38](https://github.com/tox-dev/mdformat-zola/pull/38)) by
  [@gaborbernat](https://github.com/gaborbernat).

<a name="release-1-0-1"></a>

## 1.0.1 (2026-10-18)

<a name="release-1-0-0"></a>

## 1.0.0 (2026-07-03)

<a name="release-1-0-0-features"></a> <a name="release-1-0-0-added"></a>

### Added

- Format Zola-flavored Markdown ([#2](https://github.com/tox-dev/mdformat-zola/pull/2)) by
  [@gaborbernat](https://github.com/gaborbernat).
