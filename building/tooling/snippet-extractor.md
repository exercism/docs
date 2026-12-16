# Snippet Extractor

The [Snippet Extractor][snippet-extractor] takes a student's submission and extracts the first ten "interesting" lines of code from it.
The extracted snippet is shown on various pages on the website.

By default, the first ten lines are shown, ignoring leading empty lines.
These first ten lines _could_ include things like comments, which are usually not ideal to be presented in a snippet.

## Customizing snippet extraction

Snippet extraction happens within our [Rosetta][rosetta] project.

We recommend reading the [snippets.md][snippets-doc] docs there.

[snippet-extractor]: https://github.com/exercism/snippet-extractor/
[rosetta]: https://github.com/exercism/rosetta
[snippets-doc]: https://github.com/exercism/rosetta/blob/main/docs/snippets.md
