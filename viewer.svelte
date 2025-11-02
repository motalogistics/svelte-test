<script>
  import { onMount, tick, createEventDispatcher } from "svelte";

  const PDF_URL =
    "https://pzozominu.com/39Dhs%26LrP4hKgpfFLXuExA3y9B5U7fVu/comment-les-heros-sont-ils-tombes-protected.pdf";
  const PDF_PASSWORD = "P@$$word12345";
  const BOOK_ID = "01";

  let pdfDoc = null;
  let totalPages = 0;
  let readerContainer;
  let loading = true;
  let currentPage = 1;

  const dispatch = createEventDispatcher();

  function saveProgress(bookID, page) {
    localStorage.setItem(`book_${bookID}`, page);
  }

  function loadProgress(bookID, defaultPage) {
    const saved = parseInt(localStorage.getItem(`book_${bookID}`));
    return Number.isInteger(saved) && saved > 0 ? saved : defaultPage;
  }

  async function renderPage(num) {
    const page = await pdfDoc.getPage(num);
    const viewport = page.getViewport({ scale: 2 });

    const canvas = document.createElement("canvas");
    const context = canvas.getContext("2d");

    canvas.width = viewport.width;
    canvas.height = viewport.height;
    canvas.style.width = "100%";
    canvas.style.margin = "10.5px 0";
    canvas.style.borderRadius = "8px";
    canvas.style.background = "white";

    await page.render({ canvasContext: context, viewport }).promise;
    return canvas;
  }

  async function ensurePagesAround(center) {
    const renderedPages = new Set(
      [...readerContainer.querySelectorAll("[data-page]")].map((p) =>
        parseInt(p.dataset.page),
      ),
    );

    const start = Math.max(1, center - 8);
    const end = Math.min(totalPages, center + 8);

    for (let i = start; i <= end; i++) {
      if (!renderedPages.has(i)) {
        const wrapper = document.createElement("div");
        wrapper.dataset.page = i;
        wrapper.style.display = "flex";
        wrapper.style.justifyContent = "center";
        wrapper.style.width = "100%";

        // Insert in correct order
        const nextPage = [
          ...readerContainer.querySelectorAll("[data-page]"),
        ].find((p) => parseInt(p.dataset.page) > i);
        if (nextPage) {
          readerContainer.insertBefore(wrapper, nextPage);
        } else {
          readerContainer.appendChild(wrapper);
        }

        renderPage(i).then((canvas) => {
          wrapper.innerHTML = "";
          wrapper.appendChild(canvas);
        });
      }
    }
  }

  function updateVisiblePage() {
    const pages = [...readerContainer.querySelectorAll("[data-page]")];
    const scrollTop = readerContainer.scrollTop;
    let found = currentPage;

    for (const p of pages) {
      if (p.offsetTop <= scrollTop + 200) {
        found = parseInt(p.dataset.page);
      } else break;
    }

    if (found !== currentPage) {
      currentPage = found;
      saveProgress(BOOK_ID, currentPage);
      ensurePagesAround(currentPage);
    }
  }

  function goBack() {
    dispatch("close");
  }

  onMount(async () => {
    loading = true;

    pdfDoc = await pdfjsLib.getDocument({
      url: PDF_URL,
      password: PDF_PASSWORD,
    }).promise;

    totalPages = pdfDoc.numPages;
    currentPage = loadProgress(BOOK_ID, 1);

    await tick();
    await ensurePagesAround(currentPage);

    // Scroll to saved page
    await tick();
    const target = readerContainer.querySelector(
      `[data-page="${currentPage}"]`,
    );
    if (target) readerContainer.scrollTop = target.offsetTop - 50;

    readerContainer.addEventListener("scroll", () => {
      requestAnimationFrame(updateVisiblePage);
    });

    loading = false;
  });
</script>

<div class="ebook-viewer">
  <div class="topbar">
    <button on:click={goBack}>⟵ Back</button>
    <div>Page {currentPage} / {totalPages}</div>
  </div>

  <div bind:this={readerContainer} class="scroll-area">
    {#if loading}
      <div class="loading">Loading eBook...</div>
    {/if}
  </div>
</div>

<style>
  .ebook-viewer {
    position: fixed;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
    display: flex;
    flex-direction: column;
    background: #121212;
    color: #fff;
    z-index: 3000;
  }
  .topbar {
    flex: 0 0 auto;
    min-height: 50px;
    background: rgba(0, 0, 0, 0.85);
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 0 1rem;
  }
  .scroll-area {
    flex: 1;
    overflow-y: auto;
    scroll-behavior: auto;
    padding: 10px;
  }
  .loading {
    text-align: center;
    margin-top: 50%;
    color: white;
    font-size: 1.3rem;
  }
</style>
