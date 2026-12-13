# COOK482

[COOK482](https://cook482.zjyang.dev) is a Hexo recipe blog published through GitHub Pages.
Pushes to `main` in the [recipe repository](https://github.com/COOK482/COOK482_source)
or the [Hipaper theme repository](https://github.com/COOK482/COOK482-hexo-theme-hipaper)
trigger a build and deployment.

> [!WARNING]
> **Do not push recipes, recipe images, or generated site files directly to this
> repository.** Submit recipe and image changes in
> [COOK482_source](https://github.com/COOK482/COOK482_source). This repository
> manages the publishing workflow and GitHub Pages settings. GitHub Actions
> builds the site and publishes the generated files as a Pages artifact.

## Run a build manually

Open [Build and publish COOK482](https://github.com/COOK482/COOK482.github.io/actions/workflows/publish.yml)
and select **Run workflow** on `main`. Check **Publish the built site to GitHub Pages**
to deploy, or leave it unchecked to download and inspect the build artifact.

## Renew the dispatch token

When the token expires, update `COOK482_PAGES_DISPATCH_TOKEN` in both the recipe
and theme repositories. Use a fine-grained token scoped to `COOK482.github.io`
with **Actions: Read and write**.
