# Griffin Arts Council Assets — Contributor Guide

This wiki explains how to maintain [GAC-assets](https://github.com/jchance/GAC-assets), the Griffin Arts Council's shared library of logos, brand graphics, media, and usage guidance.

The repository is a small **Jekyll** documentation site hosted on GitHub Pages at [assets.griffinarts.org](https://assets.griffinarts.org). It serves two purposes:

1. Store the original and web-ready brand files in a version-controlled place.
2. Publish a searchable, human-friendly catalog so staff, designers, partners, and vendors can find the correct file.

## Where to start

- **New contributor?** Read [Getting Started](Getting-Started).
- **Adding or replacing an asset?** Read [Adding Assets](Adding-Assets).
- **Choosing a logo or format?** Read [Logos and File Formats](Logos-and-File-Formats) and [Logo Usage](Logo-Usage).
- **Changing the letterhead?** Read [Letterhead](Letterhead).
- **Making business cards?** Read [Business Cards](Business-Cards).
- **Changing the artist agreement?** Read [Artist Agreement](Artist-Agreement).
- **Changing the artwork tags?** Read [Artwork Tags](Artwork-Tags).
- **Updating the catalog?** Read [Documentation Pages](Documentation-Pages).
- **Need to publish or diagnose a problem?** Read [Deployment and Troubleshooting](Deployment-and-Troubleshooting).

## Table of contents

1. [Getting Started](Getting-Started)
2. [How This Repository Works](How-This-Repository-Works)
3. [Adding Assets](Adding-Assets)
4. [Logos and File Formats](Logos-and-File-Formats)
5. [Logo Usage](Logo-Usage)
6. [Colors](Colors)
7. [Letterhead](Letterhead)
8. [Business Cards](Business-Cards)
9. [Artist Agreement](Artist-Agreement)
10. [Artwork Tags](Artwork-Tags)
11. [Documentation Pages](Documentation-Pages)
12. [Deployment and Troubleshooting](Deployment-and-Troubleshooting)

## Quick facts

| | |
|---|---|
| **Repository** | `jchance/GAC-assets` |
| **Site** | https://assets.griffinarts.org |
| **Framework** | Jekyll with the Just the Docs theme |
| **Local preview** | `bundle exec jekyll serve` → http://localhost:4000 |
| **Deploy trigger** | Push to `main` → GitHub Actions → GitHub Pages |
| **Asset files** | `images/` |
| **Catalog pages** | `docs/` |

> Nothing changes on the live asset site until a commit is pushed to `main` and the GitHub Actions deployment succeeds.
