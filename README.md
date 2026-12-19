# ChangeBlog

My personal blog for documenting interesting things, hardware/software projects, and technical experiments.

🌐 **Live Site:** <https://alansolidum.com>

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

## 💻 Running Locally (Native Hugo)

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

## 🐳 Running Locally with Docker

If you prefer not to install Hugo locally—or want to match the exact Hugo version used in the CI/CD pipeline—you can build and run the site inside a Docker container.

### 1. Build the Local Docker Image

From the root of the repository (ensure the `Dockerfile` is present), build the `changeblog` image:

```bash
docker build -t changeblog .
```

### 2. Run the Development Server in Docker

Mount your local repository into `/src` inside the container and start the Hugo live-reload server on port `1314`:

* **macOS / Linux (Bash/Zsh):**

  ```bash
  docker run --rm --entrypoint="" -p 1314:1314 -v "$(pwd):/src" -w /src changeblog hugo server --bind 0.0.0.0 -p 1314 -D
  ```

* **Windows (PowerShell):**

  ```powershell
  docker run --rm --entrypoint="" -p 1314:1314 -v "${PWD}:/src" -w /src changeblog hugo server --bind 0.0.0.0 -p 1314 -D
  ```

* **Windows (Command Prompt / CMD):**

  ```cmd
  docker run --rm --entrypoint="" -p 1314:1314 -v "%cd%:/src" -w /src changeblog hugo server --bind 0.0.0.0 -p 1314 -D
  ```

Open your browser and navigate to `http://localhost:1314` to preview the site. Press `Ctrl+C` in your terminal to stop and automatically remove (`--rm`) the container.

### 3. Run a One-Off Production Build in Docker

To compile the static site into your local `public/` folder without starting the web server:

* **macOS / Linux:**
  ```bash
  docker run --rm --entrypoint="" -v "$(pwd):/src" -w /src changeblog hugo --minify
  ```

* **Windows (PowerShell):**
  ```powershell
  docker run --rm --entrypoint="" -v "${PWD}:/src" -w /src changeblog hugo --minify
  ```

## ✍️ Creating New Content

Adding new content involves creating a new blog post and social link cards

### 1. To create a new blog post using the default archetype:

```bash
hugo new posts/my-new-post.md
```

### 2. Previewing Social Link Cards Locally (Open Graph & X/Twitter)

Social crawlers (Facebook, X/Twitter, LinkedIn, Slack) cannot access `http://localhost:1314` directly. To preview how your Open Graph (`og:*`) and X/Twitter Card tags render before deploying, expose your local Hugo server over a temporary public HTTPS tunnel using either **Cloudflare Tunnel** (`cloudflared`) or **ngrok**.

> **Important:** Always pass `--baseURL <TUNNEL_HTTPS_URL>/ --appendPort=false` when starting `hugo server` so `og:image` and `og:url` resolve to the public tunnel URL instead of `localhost`.

---

#### Option 1: ngrok Tunnel (Recommended)

1. **One-time auth setup:** Add your free authtoken from the [ngrok Dashboard](https://dashboard.ngrok.com/get-started/your-authtoken):
   ```bash
   ngrok config add-authtoken <YOUR_AUTHTOKEN>
   ```

2. **Start the ngrok tunnel** in Terminal 1:
   ```bash
   ngrok http 1314
   ```
   Copy the `https://<id>.ngrok-free.app` forwarding URL from the terminal dashboard.

3. **Start Hugo with the tunnel URL** in Terminal 2:
   ```powershell
   docker run --rm --entrypoint="" -p 1314:1314 -v "${PWD}:/src" -w /src changeblog hugo server --bind 0.0.0.0 -p 1314 --appendPort=false -D --baseURL https://<id>.ngrok-free.app/
   ```
   *(If running Hugo natively without Docker: `hugo server -p 1314 --appendPort=false -D --baseURL https://<id>.ngrok-free.app/`)*

---

#### Option 2: Cloudflare Quick Tunnel

Cloudflare Quick Tunnels require no account or auth token and do not display a browser warning interstitial to social scrapers.

1. **Start the Cloudflare tunnel** in Terminal 1:
   ```bash
   cloudflared tunnel --url http://localhost:1314
   ```
   Copy the generated `https://<random-subdomain>.trycloudflare.com` URL from the terminal output.

2. **Start Hugo with the tunnel URL** in Terminal 2:
   ```powershell
   docker run --rm --entrypoint="" -p 1314:1314 -v "${PWD}:/src" -w /src changeblog hugo server --appendPort=false -D --bind 0.0.0.0 -p 1314 --baseURL https://<random-subdomain>.trycloudflare.com/
   ```
   *(If running Hugo natively without Docker: `hugo server -p 1314 --appendPort=false -D --baseURL https://<random-subdomain>.trycloudflare.com/`)*

### 3. Verifying Link Previews

Before testing in external tools, open your tunnel URL in a browser, view page source (`Ctrl+U`), and confirm `<meta property="og:image" content="https://...">` uses your HTTPS tunnel domain and loads without a `404`.

#### Facebook
1. Open the [Facebook Sharing Debugger](https://developers.facebook.com/tools/debug/).
2. Paste your full tunnel page URL (e.g., `https://<tunnel-domain>/posts/<post-slug>/`) and click **Debug**.
3. Verify that `og:title`, `og:description`, and the `og:image` preview card render properly.
4. If you edit your `<head>` tags or front matter, click **Scrape Again** to bust Facebook's cache.

#### X (Twitter)
1. Log into [x.com](https://x.com) and open the post composer (no need to publish).
2. Paste your tunnel URL into the draft post text box and wait a few seconds for X to fetch the card metadata.
3. Confirm the `summary_large_image` card displays your title, summary, and banner image.
4. Alternatively, paste the tunnel URL into a multi-platform previewer such as [OpenGraph.xyz](https://www.opengraph.xyz/) or [MetaTags.io](https://metatags.io/) to inspect X, Facebook, and LinkedIn cards side by side.

### 4. Publishing  

Edit the generated file in `content/posts/my-new-post.md`. Once you are ready to publish, make sure to update the front matter to set `draft: false`.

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

2. The runner uses a Docker image equipped with Hugo and `git` to fetch the theme submodules and compile the static site (`hugo --minify`).

3. The resulting `public/` directory is published automatically to the hosting environment (GitLab Pages / custom domain `alansolidum.com`).

## 🤝 Support & Links

If you enjoy the projects, 3D models, or articles shared on the blog, feel free to connect or support my work:

* **Website:** [alansolidum.com](https://alansolidum.com)

* **Support / Tips:** [Ko-fi](https://ko-fi.com/also_)

* **Code:** [GitHub](https://github.com/asolidum) | [GitLab](https://gitlab.com/a1s0)

* **3D Printing & Hardware:** [Printables](https://www.printables.com/social/281662-also/about) | [Thingiverse](https://www.thingiverse.com/a1s0) | [Instructables](https://www.instructables.com/member/a1s0)

* **Socials:** [LinkedIn](https://www.linkedin.com/in/alansolidum) | [YouTube](https://www.youtube.com/AlanSolidum) | [Twitter/X](https://twitter.com/asolidum)