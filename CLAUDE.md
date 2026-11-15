# ai-links

A single-page directory of AI links, published on GitHub Pages. All entries live in the `R` array in `index.html`.

## Workflow

- Make every change directly on `main` and push to `main`. Do not use feature branches or PRs.
- Before adding a link, fetch `origin/main` and check the link is not already in the list.

## Adding links

- When the user gives a link, add only that link as one entry. Do not add extra entries for it, such as a separate website entry for a repo.
- Do not add links the user did not give.
- Each entry is `[name, url, category, description, "tag1,tag2"]`, with a sixth item (`"Website"` or `"Article"`) only for non-GitHub links.
- Use a category from the `C` array in `index.html`.
- Use the exact URL the user gave. Fix only the spelling or capitalization of the owner and repo name if it is wrong.
