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
- To allow dropdown menus `sphinx_design` is used (https://sphinx-design.readthedocs.io/en/latest/dropdowns.html#)
- For multi-version docs or advanced versioned documentation, consider extensions like `sphinxcontrib-versioning` and maintain clear release notes.