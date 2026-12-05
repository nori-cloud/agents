---
name: set-up-docs
description: Structure a repository's docs/ folder so Outpost can load and publish it, including the landing page, frontmatter, navigation order, relative links, and a convention check.
---

# Set up docs

## What am I looking at?

Prepare a source repository for [Outpost documentation](https://github.com/nori-cloud/factory/tree/main/apps/outpost).
The loader publishes everything under the repository's `docs/` folder and nothing else.
This skill is the only definition of the convention, and Outpost enforces it. The
repository needs no manifest.

## What layout does the loader expect?

```text
<repo>/
└── docs/
    ├── index.md        # landing page for the mount (required)
    ├── guide.md
    └── topic/
        ├── index.md    # landing page for the folder; its title names the folder
        └── details.md
```

- The tree always starts at `docs/` and holds `.md` pages only. Remote content never runs MDX.
- There is no `meta.json`. Page titles and order come from frontmatter.
- `README.md`, `AGENTS.md`, and `SKILL.md` keep their own jobs. They are not published,
  but may link to pages in `docs/`.
- Do not add frontmatter to `AGENTS.md` or `SKILL.md`; other tools read them raw.
- Keep images and videos outside `docs/`, such as on a CDN, and link to them by URL.

## What must each page contain?

- `title` frontmatter is required. `description` is recommended.
- Start with a short answer to "What am I looking at?", then the next action.
- No raw HTML. It is not rendered.
- Diagrams use fenced `mermaid` code blocks.
- Link to other pages with relative paths such as `guide.md` or `topic/index.md`.
  Links outside `docs/` become links to the source repository on GitHub.
  Root-relative links such as `/guide` are rejected as ambiguous.

## How do I control the navigation?

- A folder takes its sidebar name from the `title` of its `index.md`.
- Add an integer `order` to a page's frontmatter to place it. Lower numbers come first.
  A folder is ordered by the `order` of its `index.md`.
  Pages without `order` follow in alphabetical order.

```yaml
---
title: Deploy a service
description: Ship a service to the dev cluster.
order: 2
---
```

## How should I set up a repository?

1. Read the repository's existing documentation and decide what is worth publishing.
2. Create `docs/` and move or write pages into it, preserving existing history with `git mv`.
3. Add `docs/index.md` linking to the other pages.
4. Fix links and add `title` and `description` to every page.
5. Run the check from the Factory repository root:

   ```sh
   node apps/outpost/scripts/check-source-docs.mjs <path-to-repository>
   ```

   Fix every error. Warnings, such as a missing `description`, are advisory.
6. Open a pull request in the source repository. Do not push by default.

## How is the repository published?

Outpost owns where each repository appears. Register it by adding an entry to
`apps/outpost/src/module/docs/sources/sources.json` with these fields:

- `title`: required section name in the sidebar, such as `Actions`.
- `mount`: lowercase kebab-case path, such as `projects/actions`, or `.` to mount at the site root.
- `local`: the repository's `docs/` folder on your machine, used when `USE_LOCAL_DOCS` is on.
- `remote.repo`: `owner/name`, such as `nori-cloud/actions`.
- `remote.ref`: branch, defaults to `main`.
- `remote.private`: `true` for a private repository. Defaults to `false`.

That is a separate pull request in Factory; never invent mount paths in the source
repository. All signed-in Outpost readers can access published documents.

## Is there any external references to this documentation?

- [Outpost](https://github.com/nori-cloud/factory/tree/main/apps/outpost) — the loader and the check script.
- [Mermaid](https://mermaid.js.org/) — diagram syntax.
