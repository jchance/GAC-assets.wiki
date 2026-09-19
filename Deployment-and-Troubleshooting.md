# Deployment and Troubleshooting

## Deployment

The workflow in `.github/workflows/deploy.yml` runs whenever `main` changes:

1. GitHub Actions checks out the repository.
2. Ruby 3.3 and the Bundler dependencies are installed.
3. Jekyll builds the site.
4. The generated site is uploaded as a Pages artifact.
5. GitHub Pages deploys the artifact to `assets.griffinarts.org`.

To watch a deployment, open the repository on GitHub and select **Actions**. A green check means the deployment succeeded. Open a failed run for the exact build error and line number.

## Custom domain

The `CNAME` file contains `assets.griffinarts.org`. The domain's DNS configuration is managed outside this repository. Do not remove or rename `CNAME` unless the domain is intentionally changing.

## Common problems

### `bundle exec jekyll serve` cannot find the Gemfile

Change into the cloned `GAC-assets` folder before running commands:

```bash
cd path/to/GAC-assets
```

### Port 4000 is already in use

Run on another port:

```bash
bundle exec jekyll serve --port 4001
```

Then open http://localhost:4001.

### A download link is broken

Check the path against the exact filename in `images/`. Spaces and capitalization matter. Preview the site locally and click the link before pushing.

### The site build fails

Common causes include:

- YAML front matter is missing a closing `---`.
- A page has invalid YAML indentation.
- A Liquid tag is misspelled or not closed.
- A catalog link points to a file that was renamed or removed.
- A `color_copy` tag in `docs/colors.md` has invalid syntax.

Run the local build to see the full error:

```bash
bundle exec jekyll build
```

### The live site still shows the old version

Confirm that the commit was pushed, check the Actions deployment, and hard-refresh the browser (`Cmd+Shift+R` on macOS or `Ctrl+Shift+R` on Windows). GitHub Pages only publishes the most recent successful deployment.

## Rollback

Do not delete files blindly to fix a bad release. Revert the problematic commit or restore the last approved asset/catalog entry in a new commit, then let Actions deploy the correction.
