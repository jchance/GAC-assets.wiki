# Getting Started

## Get access

You must first be added as a collaborator on [jchance/GAC-assets](https://github.com/jchance/GAC-assets). If you do not have a GitHub account, create one at [github.com/join](https://github.com/join), then ask a repository administrator for access.

## Install VS Code

[Visual Studio Code](https://code.visualstudio.com/) is a free editor for Windows, macOS, and Linux.

Recommended extensions:

- **Markdown All in One** — Markdown preview and formatting helpers.
- **YAML** by Red Hat — catches many YAML indentation errors.
- **markdownlint** — flags common Markdown mistakes.

Any text editor works, but these instructions assume VS Code.

## Install GitHub Desktop

[GitHub Desktop](https://desktop.github.com/) provides a visual workflow for cloning, editing, committing, and pushing:

1. Install it and sign in.
2. Choose **File → Clone Repository**.
3. Select `jchance/GAC-assets`.
4. Choose a local folder and click **Clone**.

The downloaded folder is your local repository, or working copy.

## Install Ruby, Bundler, and Jekyll

This is needed to preview the documentation site locally.

### macOS

Install Ruby with [Homebrew](https://brew.sh/):

```bash
brew install ruby
```

Follow Homebrew's printed instructions to add it to your `PATH`.

### Windows

Install Ruby using [RubyInstaller](https://rubyinstaller.org/). Choose the package marked **WITH DEVKIT** and accept the optional MSYS2 setup.

### All platforms

From a terminal:

```bash
gem install bundler
cd path/to/GAC-assets
bundle install
```

## Preview locally

Run:

```bash
bundle exec jekyll serve
```

Open http://localhost:4000. Jekyll rebuilds when files are saved; refresh the browser to see changes. Press `Ctrl+C` to stop the server.

## Edit, preview, publish

1. Edit the asset or documentation in VS Code.
2. Preview the site locally.
3. Open GitHub Desktop and review the changed files.
4. Write a clear commit summary, such as `Add grayscale horizontal logo`.
5. Click **Commit to main**.
6. Click **Push origin**.
7. Watch the deployment in the repository's **Actions** tab.

For larger or uncertain changes, create a branch and pull request instead of committing directly to `main`.

## No local setup?

For a small Markdown correction, edit the file on GitHub.com using the pencil icon and create a pull request. This is convenient, but it does not provide a local preview.
