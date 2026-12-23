# Contributing to ChangeBlog

Thank you for your interest in contributing to **ChangeBlog** (`alansolidum.com`)! Whether you are fixing a typo in a post, updating a broken media link, or improving a Hugo layout template, your help is appreciated.

## 📝 Git Commit Style

This repository follows the **[Conventional Commits](https://www.conventionalcommits.org/)** specification. Clear, structured commit messages make it easy to track changes and maintain `CHANGELOG.md`.

### Commit Message Format

```text
<type>: <short, imperative summary>
```

* Use the **imperative mood** in the subject line (e.g., "Add", "Fix", "Update", "Replace" rather than "Added" or "Fixes").
* Capitalize the first word of the description after the colon.
* Do not end the subject line with a period.

### Common Commit Types

Based on the repository history, please use the following prefixes:

| Type | When to Use | Example from Repo History |
| :--- | :--- | :--- |
| **`feat:`** | Adding new features, CI/CD enhancements, or major site additions. | `feat: Change GitLab CI image with one that includes git executable` |
| **`fix:`** | Fixing broken links, deprecated Hugo parameters, or layout bugs. | `fix: Replace deprecated description param with summary param` |
| **`docs:`** | Updating documentation (`README.md`, `CHANGELOG.md`, `FUNDING.yml`). | `docs: Update Changelog with v0.1.10 changes` |
| **`style:`** | Content updates, homepage showcase tile swaps, or visual/media additions. | `style: Replace securing images post with gaining insight post in show...` |

---

## 🔍 Repository Nuances & Technical Notes

Before making changes, please keep the following codebase details in mind:

### 1. Theme Management (`themes/forty`)
* The site relies on the [`forty`](https://github.com/MarcusVirg/forty) theme, which is tracked via `.gitmodules`.
* **Do not edit files directly inside `themes/forty/`**, as those changes will not be tracked in the main repository or will be overwritten during submodule updates.
* Instead, place any HTML/template overrides in the root **`layouts/`** directory mirroring the theme's path structure.

### 2. Front Matter Conventions (`summary` vs. `description`)
* Older Hugo themes often use a `description` parameter in post front matter. In this repository, `description` has been deprecated in favor of **`summary`** (see commit `b06c2c8`).
* When creating or editing posts in `content/`, ensure you use `summary` so post previews render properly across custom `layouts/`.

### 3. Homepage Showcase Tiles (`config.toml`)
* The six featured project tiles on the landing page are controlled directly via **`config.toml`** rather than automatically pulling the latest posts.
* Updating featured posts requires modifying `config.toml` (typically committed under the `style:` prefix).

### 4. Static Assets & Media Sources
* Local images, videos, and downloadable files (such as `.scad` or 3D printing assets) live in **`static/`** and are referenced from the site root (`/`).
* Keep media file sizes optimized for fast static delivery, and verify that any external media links (e.g., YouTube or Flickr embeds) resolve properly.

### 5. Dual-Hosting / CI Awareness (GitHub & GitLab)
* While the repository is mirrored/hosted on GitHub, automated deployment is configured via **`.gitlab-ci.yml`** using a Docker image that includes both `hugo` and `git` (required to fetch the `forty` theme submodule during builds).
* Any changes to `.gitmodules` or Hugo version features must remain compatible with the GitLab CI build environment.

---

## 🔄 Pull Request Workflow

1. **Fork & Clone:** Fork the repository and clone it locally, remembering to initialize submodules:
   ```bash
   git clone --recurse-submodules https://github.com/asolidum/changeblog.git
   ```
2. **Create a Branch:** Create a descriptive branch from `main` (e.g., `fix/broken-video-link` or `docs/add-contributing-guide`).
3. **Preview Locally:** Run `hugo server -D` and inspect your changes at `http://localhost:1313` to ensure there are no Hugo build warnings, broken shortcodes, or layout regressions.
4. **Verify Production Build:** Run `hugo --minify` to confirm the site compiles cleanly without errors (do not commit the generated `public/` directory).
5. **Submit a Pull Request:** Push your branch to your fork and open a Pull Request against `main` with a clear summary of your changes.