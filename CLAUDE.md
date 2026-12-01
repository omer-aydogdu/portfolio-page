# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## About the user

The owner of this project is a product designer who is learning to code and is new to the terminal and Git.

- Explain what you're doing in plain language as you go.
- Before running any terminal command, briefly explain in simple terms what it does and why.
- Avoid jargon. When a technical term is necessary, define it in a few words.

## Project

A single-page "About me" site for a product designer based in Prague. It is plain HTML and CSS: two files, no frameworks, no build step, no dependencies. Keep it that way unless asked.

- `index.html`: all content and structure. Text is placeholder copy for the owner to replace.
- `style.css`: all styling, in a Neubrutalist style (thick black borders, hard offset shadows, clashing flat colors, heavy type). Colors, fonts, border and shadow are CSS variables at the top of `:root`. There is no dark mode; the page uses one light look on purpose.
- Fonts (Archivo Black for headings, Space Grotesk for body) load from Google Fonts in the `<head>` of `index.html`.
- To preview: `open index.html` (opens it in the default browser). Refresh the browser after edits.
