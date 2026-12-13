# COOK482

The blog is published at [cook482.zjyang.dev](https://cook482.zjyang.dev).
GitHub Actions builds the [recipe source](https://github.com/COOK482/COOK482_source)
with the [Hipaper theme](https://github.com/COOK482/COOK482-hexo-theme-hipaper)
on a GitHub-hosted runner and deploys the generated files to GitHub Pages.

## Setup and cutover

1. Add `.github/workflows/publish.yml` to this repository's `main` branch.
   Merge the `hexo/` build files into the recipe repository's `main` branch.
2. In this repository's **Actions** tab, run **Build and publish COOK482**
   with **Publish the built site to GitHub Pages** unchecked. Review the
   `github-pages` artifact, including the homepage, a recipe, and search.
3. In this repository's **Settings → Pages**, switch the source to **GitHub
   Actions** and confirm the custom domain is `cook482.zjyang.dev`. Run the
   workflow again with publishing enabled, then verify the live site and the
   redirect from `cook482.github.io`.
4. Set `COOK482_PAGES_DISPATCH_TOKEN` as an Actions secret in both the recipe
   and theme repositories. Use a fine-grained token scoped to this Pages
   repository with **Actions: Read and write**. If using an organization
   secret, restrict it to the recipe and theme repositories and confirm the
   organization plan exposes it to those repos. Merge the dispatch workflow in
   each repo and confirm a push triggers a successful deployment.
5. Disable the old server verifier and publishing jobs after the new
   deployments succeed. Remove the obsolete recipe repository secrets
   `SECRET_KEY` and `FLASK_VERIFIER_URL`.

Use the same workflow with publishing unchecked for future build-only runs.
It always builds the current `main` branches of the recipe and theme repositories.
