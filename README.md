# Research library

[Browse the topic index](wiki/library/index.md) · [Recent changes](wiki/library/log.md)

The original Markdown captures live in [notes](notes/). Each wiki source page links to its original capture, related topics and other sources that share those topics. Earlier filenames for the same note stay in Git history and in the source folders. The index displays its latest revision.

The **Organize research library** workflow updates the wiki after a note changes and checks for pending enrichment each morning. To enable Gemini research briefs, set the repository Actions secret `GEMINI_API_KEY`. The optional Actions variable `GEMINI_MODEL` selects the generation model. Without a key, the index uses the saved extracts and tags. The compiler owns `wiki/library/`. Handwritten pages can live elsewhere under `wiki/`.
