<script lang="ts">
  import { markdownToHtml } from '$lib/markdown';

  let filename = '';
  let markdown = '';
  let renderedHtml = '';
  let errorMessage = '';

  const MAX_FILE_SIZE = 1024 * 1024 * 2;

  async function loadMarkdown(file: File) {
    errorMessage = '';

    if (!file.name.match(/\.(md|markdown)$/i)) {
      errorMessage = 'Seleziona un file .md o .markdown';
      return;
    }

    if (file.size > MAX_FILE_SIZE) {
      errorMessage = 'Il file supera 2MB. Carica un file più piccolo.';
      return;
    }

    try {
      filename = file.name;
      markdown = await file.text();
      renderedHtml = await markdownToHtml(markdown);
    } catch {
      errorMessage = 'Impossibile leggere o renderizzare il file selezionato.';
    }
  }

  async function onFileChange(event: Event) {
    const input = event.currentTarget as HTMLInputElement;
    const file = input.files?.[0];

    if (!file) return;

    await loadMarkdown(file);
  }

  async function onDrop(event: DragEvent) {
    event.preventDefault();
    const file = event.dataTransfer?.files?.[0];

    if (!file) return;

    await loadMarkdown(file);
  }

  function onDragOver(event: DragEvent) {
    event.preventDefault();
  }

  function printRendered() {
    if (!renderedHtml) return;

    const printWindow = window.open('', '_blank');
    if (!printWindow) {
      errorMessage = 'Consenti le popup per poter stampare.';
      return;
    }

    const printDoc = printWindow.document;
    printDoc.open();
    printDoc.write(`
      <!DOCTYPE html>
      <html lang="it">
        <head>
          <meta charset="utf-8" />
          <title>${filename || 'Documento'}</title>
          <style>
            body { font-family: ui-sans-serif, system-ui, sans-serif; line-height: 1.6; color: #0f172a; max-width: 65ch; margin: 2rem auto; padding: 0 1rem; }
            pre { background: #0f172a; color: #e2e8f0; padding: 1rem; border-radius: 0.5rem; overflow-x: auto; }
            code { font-size: 0.92em; }
            h1,h2,h3,h4 { margin-top: 1.5em; margin-bottom: 0.5em; }
            p { margin: 0.75em 0; }
            ul, ol { margin: 0.75em 0; padding-left: 1.5rem; }
            blockquote { border-left: 4px solid #94a3b8; margin: 1em 0; padding-left: 1em; color: #475569; }
          </style>
        </head>
        <body>
          ${renderedHtml}
        </body>
      </html>
    `);
    printDoc.close();

    printWindow.onload = () => {
      printWindow.focus();
      printWindow.print();
      printWindow.onafterprint = () => printWindow.close();
    };
  }
</script>

<svelte:head>
  <title>Markdown Reader</title>
  <meta
    name="description"
    content="Carica e visualizza file markdown nel browser con SvelteKit, Tailwind CSS e sanitizzazione."
  />
</svelte:head>

<main class="mx-auto flex min-h-screen w-full max-w-6xl flex-col gap-6 px-4 py-8 md:px-8">
  <header class="space-y-2">
    <p class="inline-block rounded-full bg-sky-100 px-3 py-1 text-xs font-semibold tracking-wide text-sky-700">
      Svelte 5 + SvelteKit + Tailwind 4
    </p>
    <h1 class="text-3xl font-bold tracking-tight text-sky-900">Markdown Reader</h1>
    <p class="text-sm text-sky-600">
      Carica un file <code>.md</code> dal browser o trascinalo nell'area qui sotto.
    </p>
  </header>

  <section
    class="rounded-2xl border-2 border-dashed border-sky-300 bg-white/70 p-6 shadow-sm backdrop-blur"
    on:drop={onDrop}
    on:dragover={onDragOver}
  >
    <label class="mb-3 block text-sm font-medium text-sky-700" for="markdown-file">
      Seleziona file markdown
    </label>
    <input
      id="markdown-file"
      type="file"
      accept=".md,.markdown,text/markdown,text/plain"
      on:change={onFileChange}
      class="block w-full cursor-pointer rounded-lg border border-sky-300 bg-white p-2 text-sm text-sky-700 file:mr-3 file:rounded-md file:border-0 file:bg-sky-900 file:px-3 file:py-2 file:text-sm file:font-semibold file:text-white hover:file:bg-sky-700"
    />

    {#if errorMessage}
      <p class="mt-4 rounded-md border border-rose-200 bg-rose-50 px-3 py-2 text-sm text-rose-700">
        {errorMessage}
      </p>
    {/if}

    {#if filename}
      <p class="mt-4 text-sm text-sky-600">
        File caricato: <span class="font-semibold text-sky-900">{filename}</span>
      </p>
    {/if}
  </section>

  <section class="grid gap-6 lg:grid-cols-2">
    <article class="rounded-2xl border border-sky-200 bg-white p-5 shadow-sm">
      <h2 class="mb-3 text-lg font-semibold text-sky-900">Markdown sorgente</h2>
      <pre class="max-h-[70vh] overflow-auto rounded-lg bg-sky-950 p-4 text-xs leading-relaxed text-sky-100"><code>{markdown || '# Nessun file caricato ancora'}</code></pre>
    </article>

    <article class="rounded-2xl border border-sky-200 bg-white p-5 shadow-sm">
      <div class="mb-3 flex flex-wrap items-center justify-between gap-2">
        <h2 class="text-lg font-semibold text-sky-900">Anteprima renderizzata</h2>
        {#if renderedHtml}
          <button
            type="button"
            on:click={printRendered}
            class="inline-flex items-center gap-2 rounded-lg border border-sky-300 bg-white px-3 py-2 text-sm font-medium text-sky-700 shadow-sm transition hover:bg-sky-50 hover:border-sky-400 focus:outline-none focus:ring-2 focus:ring-sky-500 focus:ring-offset-2"
          >
            <svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
              <path stroke-linecap="round" stroke-linejoin="round" d="M17 17h2a2 2 0 002-2v-4a2 2 0 00-2-2H5a2 2 0 00-2 2v4a2 2 0 002 2h2m2 4h6a2 2 0 002-2v-4a2 2 0 00-2-2H9a2 2 0 00-2 2v4a2 2 0 002 2zm8-12V5a2 2 0 00-2-2H9a2 2 0 00-2 2v4h10z" />
            </svg>
            Stampa
          </button>
        {/if}
      </div>
      <div class="reader-prose max-h-[70vh] overflow-auto pr-2">
        {@html renderedHtml || '<p>Nessun contenuto da mostrare.</p>'}
      </div>
    </article>
  </section>
</main>
