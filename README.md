# Sophuckit Podcast - GitHub Pages (Jekyll)

This folder contains a Jekyll-ready version of the Sophuckit Podcast website.

## Directory Structure

- `_layouts/`: Common page shells (header, footer, head).
- `_episodes/`: Individual episode markdown files. Add new episodes here!
- `_guests/`: Guest profiles. Add new guests here!
- `_hosts/`: Host bios. Add Soph or Godfather here!
- `_data/`: Global site content in YAML format.
  - `about.yml`: Change "About" section text and stats here.
  - `sponsors.yml`: Update ad formats, pricing, and audience stats here.
- `assets/`: 
  - `css/`: The site's styling.
  - `fonts/`: Local font files.
  - `images/`: Logos and artwork.
  - `js/`: Interactivity and navigation logic.
- `index.html`: The main page content.

## How to use

### Local Development (Requires Ruby & Jekyll)

1.  Open a terminal in the `GitHubPages` folder.
2.  Install dependencies: `bundle install`
3.  Start the server: `bundle exec jekyll serve`
4.  Open `http://localhost:4000` in your browser.

### Hosting on GitHub Pages

1.  Create a new repository on GitHub.
2.  Push the **contents** of this `GitHubPages` folder to the repository.
3.  In GitHub settings, under **Pages**, ensure the source is set to build from the `main` branch with Jekyll.

## Managing Content

Instead of hard-coding everything into one giant HTML file, you can now manage different types of content separately:

- **Episodes**: Add a `.md` file to `_episodes/`. Include front-matter like `title`, `episode_number`, and `spotify_id`.
- **Guests**: Add a `.md` file to `_guests/`. Include front-matter like `name`, `handle`, and `occupation`.
- **Hosts**: Manage host bios in `_hosts/`. You can update Soph or Godfather's bios and quotes there.
- **Global Content**: Edit files in `_data/` to update sections like "About" or "Sponsors" without touching any HTML.



## Rebuild and publish by hand

The live site is served from the `gh-pages` branch, which holds the built output. Nothing is built by GitHub Actions: the workflow `jekyll-gh-pages.yml` is kept in the repo but disabled, so a push to `main` does not change the live site. To publish a change:

1.  Build `main` with the Gemfile in this repo (Ruby 3.3 with Bundler, or the `ruby:3.3` container image; run any container on the Mac):

        bundle install
        JEKYLL_ENV=production PAGES_REPO_NWO=princemanjee/sophuckit.github.io bundle exec jekyll build

    `PAGES_REPO_NWO` is needed because the layout reads the repository description.
2.  Replace the contents of the `gh-pages` branch with the contents of `_site/`, leaving out `Gemfile.lock`, and keep an empty `.nojekyll` file at the top so GitHub serves the files as they are.
3.  Commit and push `gh-pages`. The live site updates a minute or two later. GitHub runs its own "pages build and deployment" step for that push; it only copies the files and builds nothing.
4.  Push `main` so the source matches what is published.

GitHub Pages settings for this repo: source is the `gh-pages` branch, folder `/`. The address `cv.princerehman.com` comes from the account's main Pages site, so this repo needs no `CNAME` file.
