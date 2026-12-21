# Contribution Guidelines

Thanks for helping make Awesome GPT-Ada better. Please read this page before you open a pull request: it is short, and following it gets your entry merged faster.

## Scope

This list is about **GPT-Ada**, the frontier model OpenAI introduced on December 21, 2026, through its invite-only Voyager program.

OpenAI's older `ada` models, such as `text-ada-001` and `text-embedding-ada-002`, don't belong here, and neither do other projects that happen to be named Ada.

## What gets accepted

- Official material from OpenAI and from Voyager or platform partners.
- Tools, SDK integrations, benchmarks and experiments that work with GPT-Ada.
- Articles, videos and discussions that add facts or analysis beyond the launch post.
- Code projects have a README that explains what they do and an open source license.

The model is new and hard to access, so we don't ask for a minimum star count or project age yet.

## What gets removed

- Broken links and removed pages.
- Empty repositories, placeholders and "coming soon" projects.
- SEO pages and automated news digests that only restate the launch post.
- Projects that use GPT-Ada's name without using or studying the model.

If you see an entry like that, open an issue or a pull request that removes it.

## Adding an entry

1. Search the list first to make sure the resource is not already there.
2. Add **one entry per pull request**. Title the pull request `Add resource-name`.
3. Put the entry at the **bottom** of the most fitting category.
4. Use this format:

   ```md
   - [Name](https://example.com/page) - Short description.
   ```

   - The separator is a plain hyphen (`-`), not an en or em dash.
   - The description starts with a capital letter and ends with a period.
   - Keep it neutral and short: say what the resource is or adds, not how great it is.
   - Link to the canonical page, not to a mirror or a shortened URL.

5. Add a marker after the link if it applies (see the legend at the top of the README):

   ```md
   - [Name](https://example.com/page) 🤝 - Short description.
   ```

6. Check your change locally:

   ```sh
   npx awesome-lint README.md
   ```

## New categories

Propose a new category in a separate pull request, with at least three entries that would go into it. Add it to [llms.txt](llms.txt) too, the index that AI agents read; a new entry in an existing category needs no change there.

## Not sure?

[Open a suggestion issue](https://github.com/govard108/awesome-gpt-ada/issues/new?template=suggest-a-resource.yml) and describe the resource. We'll take it from there.

By contributing you agree to the [Code of Conduct](code-of-conduct.md) and to release your contribution under [CC0](license).
