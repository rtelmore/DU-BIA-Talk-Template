# DU / BIA Talk Template

A [Quarto](https://quarto.org) [revealjs](https://quarto.org/docs/presentations/revealjs/) template for research talks from the Department of Business Information & Analytics (BIA) at the University of Denver's Daniels College of Business.

Every talk gets DU colors, the Daniels logo, and a consistent layout. Sports analytics talks can switch on the **DU Sports Analytics Lab (DUSAL)** branding with one flag.

**Live demo:** the rendered example talk (`index.qmd`, default DU / BIA branding) is at <https://datacolorado.com/talks/du_template.html>. Ryan hosts his website on Netlify, so this demo is the rendered `index.html` copied onto that site rather than published with GitHub Pages. The GitHub Pages steps below are the standard route for any talk repo.

| Default (DU / BIA) | Sports (DU / BIA + DUSAL) |
|---|---|
| Daniels logo across the top of the cover slide | Round DUSAL logo on the cover slide |
| Footer: *Name \| Business Information & Analytics* | Footer: *Name \| DU Sports Analytics Lab* |
| Daniels logo on the closing slide | DUSAL logo on the closing slide |
| Small Daniels logo bottom-right of every slide | Same |

## Quick start

```bash
# 1. Create your talk repo from this template (see below), then clone it
gh repo create my-talk --template <owner>/DU-BIA-Talk-Template --public --clone
cd my-talk

# 2. Edit the title, subtitle, author, and slides in index.qmd

# 3. Preview with live reload
quarto preview                    # DU / BIA branding
quarto preview --profile sports   # with DUSAL branding

# 4. Publish to GitHub Pages
quarto publish gh-pages
```

## Requirements

- [Quarto](https://quarto.org/docs/get-started/) 1.4 or newer (tested with 1.8).
- Git and a GitHub account.
- Optional: the [GitHub CLI](https://cli.github.com/) (`gh`) for creating repos from the command line.
- Optional: R or Python, only if your slides run code chunks (see [Code in slides](#code-in-slides)).

## Using this repository as a template

### One-time: mark the repo as a template

The repo owner only needs to do this once.

1. On GitHub, open this repository and go to **Settings**.
2. Under **General**, tick **Template repository**.

### For each new talk

**From the GitHub website**

1. On this repo's page, click **Use this template** then **Create a new repository**.
2. Choose an owner and a name for the talk (for example `2027-informs-hockey-talk`).
3. Choose **Public** or **Private** (see the note on private repos under [Publishing](#publishing-to-github-pages)).
4. Click **Create repository**, then clone it:

   ```bash
   git clone https://github.com/<owner>/<talk-repo>.git
   cd <talk-repo>
   ```

**From the command line**

```bash
gh repo create <talk-repo> --template <owner>/DU-BIA-Talk-Template --public --clone
cd <talk-repo>
```

A repo created from a template starts with a single fresh commit. It doesn't share history with the template, so later changes to the template don't flow into existing talks.

### Make it your talk

1. **`index.qmd`**: set `title`, `subtitle`, and `author` in the front matter, then replace the example slides with your own.
2. **`_quarto.yml`**: change the `footer` text (your name) if you're not Ryan.
3. **`_quarto-sports.yml`**: change the sports `footer` too, if you'll use it.
4. **Sports talk?** Uncomment these two lines near the top of `_quarto.yml` so every preview, render, and publish (including the GitHub Action) uses the DUSAL branding:

   ```yaml
   profile:
     default: sports
   ```

   For a one-off, pass `--profile sports` to `quarto preview`, `quarto render`, or `quarto publish` instead.

## Repository contents

```
.
├── index.qmd                     # The talk itself: front matter + slides
├── _quarto.yml                   # Project config: revealjs format, theme, logo, footer, cover logo
├── _quarto-sports.yml            # "sports" profile: DUSAL cover logo and footer
├── du-theme.scss                 # DU brand theme (colors, headings, tables, footer, closing slide)
├── logos/
│   ├── du-daniels-logo-horizontal-3-clr-rgb.jpg   # Daniels College of Business / DU logo
│   ├── dusal-logo-circle.png                      # DUSAL logo, original (square, white background)
│   └── dusal-logo-circle-transparent.png          # DUSAL logo cropped to the circle with a transparent background (used in slides)
├── .github/workflows/publish.yml # GitHub Action: render and publish to GitHub Pages on push to main
├── .gitignore                    # Ignores _site/, .quarto/, and other build output
├── LICENSE                       # CC0 1.0
└── README.md
```

### `index.qmd`

The slides. It's named `index.qmd` so the rendered talk becomes `index.html`, which GitHub Pages serves at the root of the site. The example slides show each layout the theme styles:

| Slide | What it shows |
|---|---|
| Cover | Title, subtitle, and author, with the cover logo above |
| **Section Divider** | Full-bleed DU crimson slide (`# Heading {background-color="#BA0C2F"}`) |
| **Bullet Slide** | Bullets, bold text in DU maroon, and a blockquote "takeaway" with a gold rule |
| **Two Columns** | `::: columns` layout, a `.fragment` reveal, and `{.smaller}` text |
| **Table Slide** | Crimson table header with striped rows |
| **Thank You** | `{.closing-slide}`: centered logo (Daniels or DUSAL, depending on profile) and contact |

Every slide has a `::: {.notes}` block. Press **S** during the talk to open speaker view.

### `_quarto.yml`

Shared settings for the talk:

- `project`: renders only `index.qmd` (so this README isn't turned into slides) into `_site/`.
- `format: revealjs`: DU theme, Daniels logo in the corner, footer, fade transitions, no slide numbers or progress bar, and `embed-resources: true` so the output is one self-contained HTML file you can also email or open offline.
- `title-slide-attributes`: the Daniels logo across the top of the cover slide.

### `_quarto-sports.yml`

A [Quarto project profile](https://quarto.org/docs/projects/profiles.html). When the `sports` profile is active, its values are merged over `_quarto.yml`: the cover logo becomes the round DUSAL logo and the footer names the lab. Inside `index.qmd`, content can depend on the profile:

```markdown
::: {.content-visible when-profile="sports"}
Only in sports talks.
:::

::: {.content-hidden when-profile="sports"}
Only in non-sports talks.
:::
```

The closing slide uses this to pick its logo.

### `du-theme.scss`

DU colors from the [Daniels brand toolkit](https://daniels.du.edu/ocm/brand-toolkit/), defined at the top as variables:

| Variable | Hex | Used for |
|---|---|---|
| `$du-crimson` | `#BA0C2F` | Headings, links, table headers, section dividers |
| `$du-maroon` | `#8A1538` | `###` headings, bold text |
| `$du-gold` | `#A89968` | Heading underline, blockquote rule |
| `$du-gray-dark` | `#303030` | Body text |
| `$du-gray-medium` | `#53565A` | Subtitle, footer |
| `$du-gray-light` | `#D6D2C4` | Spare neutral |

Comments in the file explain the few `!important` rules, which are needed because Quarto injects its own footer and logo styles after the theme.

## Writing slides

| You want | Write |
|---|---|
| New slide | `## Slide title` |
| Section divider | `# Section title {background-color="#BA0C2F"}` |
| Speaker notes | `::: {.notes}` ... `:::` |
| Reveal one item at a time | `::: {.incremental}` around a list, or `{.fragment}` on an element |
| Smaller text on a dense slide | `## Title {.smaller}` |
| Two columns | `::: columns` with `::: {.column width="50%"}` children |
| Hide a slide without deleting it | Wrap it in `<!-- ... -->` |
| Image | `![](figures/plot.png){fig-align="center" width="70%"}` |

Put your own images in a folder such as `figures/`. With `embed-resources: true` they're bundled into the HTML automatically.

See the [Quarto revealjs guide](https://quarto.org/docs/presentations/revealjs/) for everything else.

### Code in slides

The template doesn't run any code, so it renders with Quarto alone. If you add R or Python chunks:

- Install R (with `rmarkdown`/`knitr`) or Python (with `jupyter`) locally.
- To avoid needing them on GitHub too, add this to `_quarto.yml` and commit the `_freeze/` folder that rendering creates:

  ```yaml
  execute:
    freeze: auto
  ```

  The GitHub Action then reuses your saved results instead of re-running the code.

## Rendering locally

```bash
quarto preview                    # live-reloading preview in your browser
quarto render                     # writes _site/index.html
quarto render --profile sports    # same, with DUSAL branding
```

`_site/index.html` is a single self-contained file. You can present from it offline, or email it. `_site/` is git-ignored, so build output never ends up on `main`.

To print or save a PDF, open the talk in Chrome and add `?print-pdf` to the URL, then print to PDF.

## Publishing to GitHub Pages

The talk is published from a `gh-pages` branch that Quarto manages for you. Your source stays on `main`; the rendered HTML lives only on `gh-pages`. The talk ends up at:

```
https://<owner>.github.io/<talk-repo>/
```

> **Private repos:** GitHub Pages from a private repository needs a paid GitHub plan (Pro, Team, or Enterprise). On a free account, make the talk repo public. Even when the repo is private, the published Pages site itself is public unless your organization's Enterprise plan restricts Pages access.

### Walkthrough: publishing the example talk in this repo

These steps publish the rendered `index.qmd` in this template repo as a live demo. They're the same steps you'd follow in any talk repo made from the template.

1. **Commit and push everything to `main`**, including `.github/workflows/publish.yml`:

   ```bash
   git add -A
   git commit -m "Add talk template"
   git push origin main
   ```

2. **Preview it locally** to check it looks right (optional):

   ```bash
   quarto preview          # or: quarto preview --profile sports
   ```

3. **Publish to the `gh-pages` branch** from the repo folder:

   ```bash
   quarto publish gh-pages          # or: quarto publish gh-pages --profile sports
   ```

   Quarto asks you to confirm the destination, renders `index.qmd`, creates the `gh-pages` branch, pushes the rendered site to it, and opens the URL in your browser. Your `main` branch isn't touched.

4. **Commit the `_publish.yml` file** Quarto just created. It records where the talk is published:

   ```bash
   git add _publish.yml
   git commit -m "Record GitHub Pages destination"
   git push origin main
   ```

5. **Check the Pages setting** on GitHub under **Settings → Pages**. **Source** should be **Deploy from a branch**, with branch `gh-pages` and folder `/ (root)`. If it isn't set already, set it and click **Save**.

6. **Open the talk** at `https://<owner>.github.io/<repo>/`. A first publish can take a minute or two to appear.

7. **Updating it later.** Either run `quarto publish gh-pages` again, or just push to `main` and let the GitHub Action republish it (see Option 2 below).

> **Custom domains:** if your `<owner>.github.io` site uses a custom domain, GitHub serves project sites under that domain (for example `https://example.com/<repo>/`). That only works when the custom domain is itself hosted on GitHub Pages. If your site is hosted elsewhere (Netlify, for example), copy the rendered `_site/index.html` onto that site instead. It's a single self-contained file, so nothing else is needed.

> **Note for the template repo itself:** the Action skips repositories marked as a template. Once you tick **Settings → Template repository**, updates to this repo's demo need `quarto publish gh-pages` (step 3). Talk repos created from the template aren't templates, so the Action works there.

### Option 1: publish from your computer

1. Commit and push your work to `main`.
2. Run:

   ```bash
   quarto publish gh-pages
   # or, for a one-off sports render:
   quarto publish gh-pages --profile sports
   ```

   Quarto renders the talk, creates or updates the `gh-pages` branch, pushes it, and opens the published URL.
3. The first time, Quarto also creates `_publish.yml`, which records the destination. Commit it.
4. The first time, also check **Settings → Pages** on GitHub: **Source** should be **Deploy from a branch**, with branch **`gh-pages`** and folder **`/ (root)`**. GitHub usually turns this on by itself when a `gh-pages` branch is first pushed; if it didn't, set it and save.

Re-run `quarto publish gh-pages` whenever you want to update the live talk.

### Option 2: publish automatically with GitHub Actions

`.github/workflows/publish.yml` renders and publishes the talk on every push to `main` (and on demand from the **Actions** tab).

1. Do Option 1 once. The Action needs the `gh-pages` branch to already exist; until it does, the workflow skips publishing and leaves a notice instead of failing.
2. Commit `_publish.yml` and push.
3. In **Settings → Actions → General → Workflow permissions**, make sure **Read and write permissions** is selected so the Action can push to `gh-pages`. (The workflow requests `contents: write`, but an organization policy can override it.)
4. From then on, every push to `main` updates the live talk. Watch progress under the **Actions** tab.

For a sports talk, the Action uses the DUSAL branding only if `profile: default: sports` is uncommented in `_quarto.yml`.

The workflow doesn't run in the template repository itself (it checks GitHub's "is template" flag), so the template never tries to publish.

### Taking a talk offline

In **Settings → Pages**, click **Unpublish site**, or delete the `gh-pages` branch.

## Updating the template

Brand changes (colors, logos, footer styles) belong in this template repo. Existing talk repos won't pick them up automatically; to update one, copy the changed `du-theme.scss`, `logos/`, or `_quarto*.yml` files into it.

## License

[CC0 1.0 Universal](LICENSE). The DU, Daniels, and DUSAL logos are University of Denver marks and are included only for use in University of Denver talks.
