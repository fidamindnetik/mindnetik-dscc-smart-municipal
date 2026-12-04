# Mindnetik Smart Municipal Portfolio for DSCC

Showcase website for Mindnetik's proposed portfolio of 40 digital, AI and operational solutions for Dhaka South City Corporation (DSCC).

## What's inside

- `index.html` - the whole site: map of the portfolio, searchable catalogue, product details, first-stage priorities, engagement approach and the AI assistant
- `assets/` - Mindnetik logo files (colour, white and the dot mark)

No build step. Open `index.html` in a browser, or publish it with GitHub Pages.

## Publish with GitHub Pages

1. Push this folder to a GitHub repository.
2. In the repository, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, pick `main` and `/ (root)`, then save.
4. The site appears at `https://<your-username>.github.io/<repository-name>/` after a minute or two.

## About the AI assistant

The assistant and the "Generate brief with AI" feature call Claude only when the page is opened inside Claude. On GitHub Pages they fall back to matching keywords against the catalogue. To make the AI live on the public site, connect the chat to a small backend that calls an AI API (for example the Claude API). Keep the API key on the server, never in this page.

## Note

The products listed are proposed opportunities for discussion. They don't mean DSCC has requested, approved or currently lacks these systems.
