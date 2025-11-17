# General

We want TEKSI modules to be technically as similar and simple as possible to avoid extra maintenance and high development costs. This Guide is meant to list mandatory elements and architecture choices for TEKSI modules documentation.

## Documentation process
We rely on similar git based development process as QGIS, see [here](https://docs.qgis.org/latest/en/docs/developers_guide/git.html#) for more informations about how to contribute using git.

## Prerequisites 
As we rely on git/GitHub, you will need a GitHub account to contribute.

## Getting started

In a few steps :
1. Fork your favorite TEKSI Module
2. Create a new branch
3. Extend documentation
4. Propose documentation extension through a pull request

See https://github.com/teksi/Home/wiki/TEKSI-GitHub-Guide for a more detailed step by step guide.

## Restructured Text Format

The currently used format for the documentation is based on sphinx which require Restructured Text Format (.rst) for its writing.
It is similar to Markdown and can be generated online if needed

TODO : Document how to transform to RST format.

About comments

# Sphinx version directives

Sphinx provides three built‑in “version” directives for documenting lifecycle/status of features:

- **versionadded**
```rst
.. versionadded:: 1.2

   This feature/option was introduced in 1.2.
```

- **versionchanged**
```rst
.. versionchanged:: 2.0

   Behaviour X was modified to do Y.
```

- **deprecated**
```rst
.. deprecated:: 2.5

   Use ``new_function()`` instead.
```

## Notes and best practices
- A line beginning with `.. ` is a reStructuredText comment unless it matches a recognized directive name. Use the exact directive (two dots, directive name, two colons) so Sphinx renders it.
- Place these directives inside the docstring (for autodoc) or in the `.rst` file that Sphinx builds. Indent any explanatory paragraph under the directive.
- There is no core `.. versionremoved::` directive in Sphinx. Typical approaches:
  - Mark as deprecated first with `.. deprecated:: <ver>`, then record removal in release notes or use `.. versionchanged:: <ver>` to indicate removal.
  - Maintain a changelog/release-notes page where removals are explicitly recorded.
- If you use Google/Numpy docstring styles with napoleon, use the corresponding sections and Napoleon will convert them:
  - Google/Numpy: `Versionadded: <ver>`, `Versionchanged: <ver>`, `Deprecated: <ver>`

## Extensions and tooling
- Ensure `conf.py` enables needed extensions: at minimum `sphinx.ext.autodoc` and `sphinx.ext.napoleon` (if you use Google/Numpy docstrings).
- For multi-version docs or advanced versioned documentation, consider extensions like `sphinxcontrib-versioning` and maintain clear release notes.
