# Vibe Demo

This repository backs the static site served at [https://scottmreed.github.io/vibe_demo](https://scottmreed.github.io/vibe_demo). The site is built from the `public` branch and provides quick links to interactive demos like the CSV Tool, Snake Game, and To-Do List.

The GitHub Pages workflow is configured to publish from the `docs/` directory, so the static assets that power the site live inside that folder.

## Development

To preview the site locally, you can open `docs/index.html` in your browser or serve the `docs/` directory using any static file server, for example:

```bash
python -m http.server 4000 --directory docs
```

Then visit [http://localhost:4000](http://localhost:4000).

## Deployment

Pushes to the `public` branch will automatically update the published site via GitHub Pages.
