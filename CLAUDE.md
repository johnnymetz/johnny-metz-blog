# CLAUDE.md

Hugo blog (PaperMod theme) at johnnymetz.com. Posts live in `content/posts/*.md`. `demo/` is a Django app with code backing older posts. New posts don't need demo code: verify snippets ad hoc (e.g. a throwaway script in the scratchpad) instead of adding to `demo/`, unless asked.

## Commands

```
make run                 # hugo server with drafts + future posts
hugo new posts/xxx.md    # new post from archetypes/default.md (starts as draft: true)
pre-commit run --all-files
make updatesubmodules    # bump PaperMod theme
```

Demo app: `cd demo`, `docker compose up` (Postgres on 5433), `pytest`. Ruff config is in `pyproject.toml`.

## Branches and deploys

- `dev` is the default branch and deploys to https://dev.johnnymetz.com (drafts and future posts are built).
- `prod` deploys to https://johnnymetz.com.
- Netlify builds on every push; config is in `netlify.toml`.
- Posts, and any other multi-commit work whose history is worth keeping, go through a branch and a PR into `dev`, **squash merged** (the repo allows nothing else). `dev` gets one commit per PR; the draft commits stay on the PR (`git fetch origin pull/<N>/head` to get them locally).
- Everything else (quick, single-commit changes) is committed and pushed straight to `dev`.
- No merge commits anywhere. Promote dev to prod by rebasing `prod` onto `dev`, then push `prod`.
- Hugo version is pinned in `netlify.toml` (`HUGO_VERSION`); bump it there.

## Promoting posts

Once a post is live on prod, it gets promoted two ways:

- **Email**: the existing "Johnny Metz Blog" Mailchimp campaign emails the audience of the same name (signup form: `layouts/partials/subscription-form.html`), with the subject `This Week on the Blog — MM/DD/YYYY`. It sends automatically from the RSS feed (`/index.xml`) on Thursdays around 7 AM PT when there's a new post, and skips weeks without one. Don't create a new campaign for a post, and never send, schedule or edit one without explicit approval. The Intuit Mailchimp MCP is useful for checking sends, opens and clicks.
- **Reddit**: a post in the most relevant subreddit (e.g. r/django). Once the thread has any feedback (comments or upvotes), link it at the bottom of the post: `Discuss: [Reddit](<thread URL>)`.

## Conventions

- Posts use front matter like existing posts: quoted `title`, `date` with offset, `tags`, `ShowToc: true`, `cover.image` under `static/covers/`.
- Don't commit `public/` or `resources/_gen/`; both are build output.
- `themes/PaperMod` is a git submodule. Run `git submodule update --init --recursive` after a fresh clone.
- Target the latest release of Django, Python, and every other package in posts, doc links, and verification scripts (e.g. a fresh `uv venv` in the scratchpad with the newest Python the package supports), unless told otherwise.
