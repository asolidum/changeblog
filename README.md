# ChangeBlog

My personal blog for documenting interesting things, hardware/software projects, and technical experiments. 

🌐 **Live Site:** [https://alansolidum.com](https://alansolidum.com)

---

## 📖 Background & Architecture

This site has evolved over time to optimize for speed, maintainability, and zero-cost hosting:
1. **WordPress (DreamHost):** The original iteration of the site.
2. **Jekyll (GitHub Pages + Flickr):** Migrated to a static site generator to eliminate hosting costs and achieve a massive performance boost.
3. **Hugo (Current):** Currently built using [Hugo](https://gohugo.io/), an ultra-fast static site generator written in Go, styled with a customized version of the [Forty](https://github.com/MarcusVirg/forty) theme.

### Repository Structure
* `archetypes/` — Content templates for generating new posts and pages.
* `content/` — Markdown files containing all blog posts, project write-ups, and the About page.
* `layouts/` — Custom HTML template overrides for the base theme.
* `static/` — Static assets (images, videos, 3D printing files, etc.) served directly at the root URL.
* `themes/` — Contains the `forty` theme (managed via Git submodule / manual clone).
* `config.toml` — Main Hugo configuration file (site metadata, navigation menus, homepage tiles, and social links).
* `.gitlab-ci.yml` — CI/CD pipeline configuration for automated builds and deployment.

---

## 💻 Running Locally

### Prerequisites
* **Git**
* **Hugo** (Extended version recommended). You can install it via your package manager:
  * **macOS (Homebrew):** `brew install hugo`
  * **Linux (Snap/Apt):** `sudo apt install hugo` or `snap install hugo`
  * **Windows (Winget):** `winget install Hugo.Hugo.Extended`

### 1. Clone the Repository
Clone the repository to your local machine:
```bash
git clone https://github.com/asolidum/changeblog.git
cd changeblog
```

### 2. Install the Theme
The `forty` theme must be initialized or cloned into the `themes/` directory separately before building the site. 

If using Git submodules:
```bash
git submodule update --init --recursive
```

Alternatively, clone the theme directly into the `themes` folder:
```bash
cd themes
git clone https://github.com/MarcusVirg/forty
cd ..
```

### 3. Start the Local Development Server
Run Hugo's embedded web server with live-reload enabled:
```bash
hugo server -D
```
* Note: The `-D` flag includes posts marked as `draft: true`.
* Open your browser and navigate to `http://localhost:1313` to view the site. Any changes made to `content/`, `layouts/`, or `config.toml` will automatically refresh in the browser.

---

## ✍️ Creating New Content

To create a new blog post using the default archetype:
```bash
hugo new posts/my-new-post.md
```
Edit the generated file in `content/posts/my-new-post.md`. Once you are ready to publish, make sure to update the front matter to set `draft: false`.

---

## 🚀 Building & Deployment

### Manual Production Build
To generate the static HTML/CSS/JS files for production:
```bash
hugo --minify
```
This outputs the complete static website into the `public/` directory, ready to be served by any static web host or CDN.

### Automated CI/CD Deployment
This repository includes a `.gitlab-ci.yml` configuration for automated deployments via GitLab CI:
1. Pushing commits to the `main` branch triggers the CI pipeline.
2. The runner uses a Docker image equipped with Hugo and `git` to fetch the theme submodules and compile the static site (`hugo`).
3. The resulting `public/` directory is published automatically to the hosting environment (e.g., GitLab Pages / custom domain `alansolidum.com`).

---

## 🤝 Support & Links

If you enjoy the projects, 3D models, or articles shared on the blog, feel free to connect or support my work:

* **Website:** [alansolidum.com](https://alansolidum.com)
* **Support / Tips:** [Ko-fi](https://ko-fi.com/also_)
* **Code:** [GitHub](https://github.com/asolidum) | [GitLab](https://gitlab.com/a1s0)
* **3D Printing & Hardware:** [Printables](https://www.printables.com/social/281662-also/about) | [Thingiverse](https://www.thingiverse.com/a1s0) | [Instructables](https://www.instructables.com/member/a1s0)
* **Socials:** [LinkedIn](https://www.linkedin.com/in/alansolidum) | [YouTube](https://www.youtube.com/AlanSolidum) | [Twitter/X](https://twitter.com/asolidum)