# AGENTS.md

For building and running the site locally, see README.md.

## Writing style

Text follows the *Chicago Manual of Style* (CMOS):
- em dashes without spaces (“architecture—but”)
- headline-style capitalization; prepositions lowercase (“Going Deeper into the Details”)
- serial comma; punctuation inside quotation marks
- DDD terms lowercase in running text (“domain story,” “bounded context”)

## Theme customizations

Override only what is needed, so theme updates still apply:
- texts: `_data/ui-text.yml` (merged with the theme’s; use `false` to hide a text)
- navigation: `_data/navigation.yml`
- extra `<head>` content: `_includes/head/custom.html`
