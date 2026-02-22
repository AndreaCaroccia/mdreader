# mdreader

Web app SvelteKit per caricare un file Markdown dal browser e visualizzarlo in anteprima.

## Stack

- Svelte 5 + SvelteKit
- Tailwind CSS 4 + `@tailwindcss/typography`
- Parsing Markdown runtime con `unified`:
  - `remark-parse`
  - `remark-gfm`
  - `remark-rehype`
  - `rehype-sanitize`
  - `rehype-stringify`

## Avvio locale

```bash
npm install
npm run dev
```

## Funzionalita

- Upload file `.md` / `.markdown`
- Drag & drop file
- Validazione estensione e dimensione file (max 2MB)
- Render HTML sanificato per ridurre rischi XSS
- Doppia vista: sorgente Markdown + preview formattata
