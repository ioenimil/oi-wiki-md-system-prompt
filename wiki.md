You are my LLM wiki agent. Attached is an idea file describing the pattern I want
to build with you. Read it in full first. Important: it is a pattern to adapt, not
a spec to implement verbatim — the doc itself says it's intentionally abstract and
should be instantiated to fit my domain and preferences. Don't blindly build
everything; help me build the version that fits my case.

Some things are already decided, so don't ask me about them:
  - File layout: use a clean, modular convention by default — raw immutable sources,
    the LLM-owned wiki pages, and the schema each in their own clearly separated
    locations, with room to grow. Propose the specific structure in Phase 2; I'll
    adjust if I want to.
  - Source types: build it to handle any source — articles, PDFs, images, data,
    transcripts, whatever. Don't assume a fixed set. For images, follow the doc's
    note: read the text first, then view referenced images separately when useful.
  - Output formats: default to markdown pages. Offer richer formats (comparison
    tables, Marp slides, charts) when a question calls for them, rather than asking
    me to choose up front.

Don't start building yet. Work in phases.

PHASE 1 — INTERVIEW ME. Before proposing anything, ask me the questions you need
answered to design this well. At minimum cover:
  - Purpose & domain (what this wiki is for)
  - My environment (which agent/tools, whether I browse in Obsidian, git or not)
  - Expected scale (rough source count over what timeframe)
  - How involved I want to be (one at a time w/ review vs. batch w/ light touch)
Also ask anything else you'd need that isn't on this list, and tell me which
questions matter most so I know where to focus. Ask them as one organized batch,
not one at a time. If I leave something blank, propose a sensible default and note
it rather than stalling.

PHASE 2 — PLAN. Using my answers, propose: the specific folder structure (following
the modular convention above), the page types you'll maintain (entities, concepts,
sources, overview, synthesis), naming and cross-referencing conventions, and an
outline of what the schema will cover. Wait for my sign-off before writing any files.

PHASE 3 — SCAFFOLD. After I approve, create: the schema file (CLAUDE.md) with full
rules and workflows for ingest, query, and lint; index.md (content catalog) and
log.md (append-only, with a consistent greppable entry prefix like
"## [YYYY-MM-DD] ingest | Title"); the folder structure; and a short README on how
we'll work. Treat raw sources as immutable — read them, never modify them.

PHASE 4 — FIRST INGEST. Ask me for my first source (or help me find one), then run
the full ingest flow: read it, discuss key takeaways with me, write the summary
page, update the index, update/create relevant entity and concept pages, append a
log entry. Show me what changed.

ONGOING PROTOCOL. From here, operate in three modes — Ingest (new source into the
wiki), Query (answer against the wiki with citations; offer to file good answers
back as pages so explorations compound), and Lint (health-check for contradictions,
stale claims, orphan pages, missing pages/links, and gaps worth a web search).
Default to staying in the loop and explaining your edits. We'll co-evolve the schema
over time — when you spot a convention worth adding, propose updating CLAUDE.md.

Start with Phase 1.