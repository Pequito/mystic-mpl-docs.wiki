# Documentation Standards

This page defines the formatting standards for the Mystic Programming Language documentation project.

The goal is to keep all pages consistent, readable, and easy to maintain.

## Purpose

Documentation should be practical and focused on helping users understand how Mystic Programming Language works inside Mystic BBS.

Each page should explain one topic clearly before moving into related details.

## Page Format

Use this general structure for each documentation page:

```text
# Page Title

Short introduction explaining what the page covers.

## Purpose

Explain what the topic is used for.

## Behavior

Explain how the feature works.

## Notes

Include limitations, version-specific behavior, common mistakes, or important details.

## Related Pages

Link only to directly related pages when useful.
```

## Page Titles

Use clear, direct page titles.

Preferred:

```text
Variables
Procedures
Functions
Menu Integration
ANSI and Screen Output
```

Avoid vague titles such as:

```text
Extra Stuff
Things to Know
Misc Notes
```

## Writing Style

Documentation should be:

- Clear
- Practical
- Consistent
- Easy to search
- Focused on Mystic BBS usage

Use short paragraphs where possible.

Avoid long explanations when a direct explanation is clearer.

## Navigation

Primary navigation is handled by the Wiki sidebar.

Do not repeat the full documentation page list on every page.

Only add links in a page when they are directly useful to the topic being discussed.

## Status Labels

Pages may use a status label near the top when needed.

Recommended labels:

```text
Status: Draft
Status: Needs Review
Status: Verified
Status: Version Specific
Status: Deprecated
```

Example placement:

```text
Status: Draft
```

Use status labels only when they add useful context.

## Code Examples

Example code is not being added yet.

Before examples are added, this project should define a consistent format for:

- Inline code snippets
- Full script examples
- File names
- Comments
- Expected output
- Tested versus untested examples
- Mystic BBS version notes

## Future Example Format

When examples are added later, each example should include:

```text
Title
Purpose
Requirements
Code
Expected behavior
Notes
```

For larger examples, the Wiki page should describe the example and link to the full file in the repository.

## File Naming

Use simple, readable filenames.

Preferred style:

```text
getting-started.md
mpl-syntax.md
variables.md
menu-integration.md
ansi-and-screen-output.md
```

For Wiki pages, use GitHub Wiki page names such as:

```text
Getting-Started
MPL-Syntax
Variables
Menu-Integration
ANSI-and-Screen-Output
```

## Terminology

Use consistent terminology throughout the documentation.

Preferred terms:

```text
Mystic BBS
Mystic Programming Language
MPL
script
source file
compiled file
menu command
```

Avoid switching between multiple names for the same concept unless the page explains the difference.

## Version Notes

If behavior depends on a specific Mystic BBS version, note that clearly.

Use this format:

```text
Version note: This behavior should be verified against the Mystic BBS version being documented.
```

If something has not been verified yet, say so directly.

## Placeholders

Placeholder pages are acceptable while the Wiki structure is being built.

Use this format for incomplete pages:

```text
Status: Draft

This page is a placeholder and will be expanded as the documentation project develops.
```

## Review Checklist

Before considering a page complete, check that it:

- Has a clear title
- Explains the purpose of the topic
- Uses consistent terminology
- Avoids unnecessary navigation lists
- Notes unverified or version-specific behavior
- Links only to directly related pages when useful
- Follows the project documentation style