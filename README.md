# Research library

[Browse the topic index](wiki/library/index.md) · [Recent changes](wiki/library/log.md)

The original Markdown captures live in [notes](notes/). Each wiki source page links to its original capture, related topics and other sources that share those topics. Earlier filenames for the same note stay in Git history and in the source folders. The index displays its latest revision.

The **Organize research library** workflow updates the wiki after a note changes and checks for pending enrichment each morning. To enable Gemini research briefs, set the repository Actions secret `GEMINI_API_KEY`. The optional Actions variable `GEMINI_MODEL` selects the generation model. Without a key, the index uses the saved extracts and tags. The compiler owns `wiki/library/`. Handwritten pages can live elsewhere under `wiki/`.

## Project research

Create a project in NotesApp with tags, a research question and an optional cadence. The workflow processes due or explicitly requested deep dives and saves cited Markdown reports under `notes/research-digests/`. Projects can use saved evidence alone or add source discovery from Crossref and GitHub. Each scheduled period and manual request has a stable identifier so retries reuse the same result. Reports sync back to the project's **Deep dives** section in NotesApp. The **Weekly research review** workflow also checks the previous seven days each Monday.
