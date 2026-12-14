# AGENTS.md

This is Fred's personal blog (Gatsby + MDX). Posts live in `content/posts/<slug>/index.mdx`.

## Writing posts: the voice is Fred's

Fred's blog posts are in his own voice, about his own life and work. Do not invent his story.

- **Do not generate first-person narrative.** No scenes, anecdotes, pacing beats, sensory
  detail, or "I felt / I noticed" lines that Fred did not give you. Examples of what to avoid:
  an invented moment such as "checking results at red lights" or "laptop closed in the
  passenger seat".
- **Use only facts Fred stated** in this session or in sources he pointed you to (his notes,
  docs, past posts). Quote or paraphrase them closely. Do not add details to make a story
  flow.
- **Leave TODOs where voice is needed.** Mark them `TODO(Fred): <the question to answer>`.
  List the facts you do have under the TODO so he can write from them.
- **Your job is organizing research:** outlines, comparisons, tables, summaries of sources,
  and accurate numbers with their source. Keep each claim traceable to a source.
- **Flag guesses.** If you must assume something, say so in chat. Do not put it in the post as
  fact.
- **Do not name employers, coworkers, or private details** unless Fred supplied them for the
  post.
- Do not remove the TODO markers or write the voice sections yourself unless Fred asks.
  Even then, stay within the facts he gave.

## Workflow

- Work on a branch. Ask Fred before pushing or opening a PR, unless he has asked for it.
- Posts use frontmatter: `title`, `date`, optional `banner`. Tables work (remark-gfm).
- Before publishing, TODO markers and `{/* ... */}` notes must be removed. Check with:
  `grep -rn "TODO(Fred)" content/posts`.
