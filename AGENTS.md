# Agent Instructions

## General

- **Disclosure:** The repository is public and open source.

## Release Notes

- **Layout:** Use a flat list for every release, including major releases. The only headings are the version headings for the major release reminder.
- **TypeScript updates:** When a major release targets a new TypeScript version, open with two items. First name the version, as in “Updated the config for TypeScript 7.1.” Then give the peer dependency range from `package.json`, as in “Bumped peer dependency version to `typescript@>=7.1.2`.”
- **Major release reminder:** For a new patch on the `<major>.0` line, copy the previous patch’s `### <major>.0.0` block as published. If there’s no block to copy, put only the published top-level items from `<major>.0.0` under that heading. Follow with `### <release-version>` and the new items.
