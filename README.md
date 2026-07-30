# blog-content

Articles for [blog.chapellu.fr](https://blog.chapellu.fr).

This repo holds content only — no application code. The Astro app that renders
it lives in `chapellu/cucco-team` (`apps/blog/`) and pulls this repo into a
shared volume with a `git-sync` sidecar, polling roughly every 60 seconds.
**Merging to `main` publishes.**

## Layout

```
content/<slug>.mdx    one article per file, flat, kebab-case slug
```

Publication date and pillar live in the frontmatter, not in the filename or the
directory structure — so there is nothing to keep in sync.

```yaml
---
title: "Every Homelab I Built Died in a Cardboard Box"
description: "One sentence that has to work as a social card."
pillar: "architecture-platform-engineering"   # or cloud-iac | applied-ai | career
publishDate: 2026-07-30
series: "Production in Miniature"             # optional
seriesOrder: 0                                # optional
tags: ["platform-engineering", "kubernetes"]
---
```

MDX, so articles can embed Mermaid diagrams and interactive components.

## Workflow

1. **Ideas** are GitHub issues on this repo. One issue = one idea; the body and
   comments are where it gets sharpened. The `ready` label means it is ready to
   be written.
2. **Drafting** is a manual Claude Code session — "write issue #12". Claude
   writes the MDX and opens a pull request from `draft/<slug>`.
3. **Review** happens on the PR, against the checklist in its description.
4. **Merge** publishes, via `git-sync`.

## Editorial line

Four pillars: **Architecture & Platform Engineering** (the flagship), **Cloud &
Infrastructure-as-Code**, **Applied AI in engineering**, and **Career & ways of
working**. Subjects stay technical or career — there is no article *about* my
personal life. But this is a personal blog serving a personal brand, so my own
life is allowed to open or frame a technical piece when it explains a real
constraint (the unpredictable hour that pushed the homelab out of the flat, say).
A short touch. It motivates the article; it is never the subject.

Voice: first person, always — never "we" or "our". Lived experience as the
teaching device rather than abstract theory. Opinions are sharp but anchored in a
system that actually runs, including criticism of my own past decisions. Humour
is seasoning, not structure. Written for competent engineers who are not
necessarily specialists in the specific subject.
