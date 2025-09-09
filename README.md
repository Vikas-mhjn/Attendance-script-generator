# Attendance Script Generator

A web tool to generate JavaScript snippets for automating attendance marking.

## Features
- Enter roll numbers (comma, space, or newline separated).
- Optional prefix, suffix, and zero-padding.
- Choose detection mode: checkbox `value`, `data-roll`, or row text.
- Copy script and paste into your browser’s console.

## Deployment

### Netlify
1. Push this repo to GitHub.
2. Connect the repo to [Netlify](https://netlify.com).
3. Set build command: `none`
4. Publish directory: `./`

Your site will be live on `https://<project>.netlify.app/`.

### Local Usage
Simply open `index.html` in your browser.
