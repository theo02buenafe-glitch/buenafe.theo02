# Losing the Canopy

An educational, single-page website about deforestation: how much forest the world is losing, what drives it, why it matters, the Philippines case, and what is working. It includes animated numbers, flip cards for the causes, a live forest-loss ticker and a saved actions checklist.

Plain HTML, CSS and JavaScript in one file. No build step and no dependencies.

## Preview

> Add a screenshot here, for example `![Preview](images/preview.png)`.

## Run it locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Publish with GitHub Pages

1. Push the files to a GitHub repository.
2. Open **Settings, then Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, and save.
4. Your site appears at `https://YOUR-USERNAME.github.io/REPOSITORY-NAME/`. If the repository is named `YOUR-USERNAME.github.io`, the site is at `https://YOUR-USERNAME.github.io/`.

## Project structure

```
index.html        The whole page (markup, styles and scripts)
images/           Optional hero.jpg for the hero background
LICENSE           MIT
```

## Editing the content

- Stat cards and bars: search `index.html` for `data-count` and `data-v`.
- Cause cards: the section with `id="causes"`.
- Actions checklist: the `ITEMS` list near the end of the file.
- Sources: the `id="sources"` section. Update the numbers and links together.

## Data sources

Figures come from the FAO Global Forest Resources Assessment 2025, Global Forest Watch (University of Maryland and WRI), and Philippine government data. Each claim is linked in the sources list on the page. Check those links for newer numbers before updating.

## Contributing

Fork the repository, make your change in a branch, and open a pull request. Cite a source for every new number, keep text in plain language, and test on a narrow mobile screen.

## License

[MIT](LICENSE)
