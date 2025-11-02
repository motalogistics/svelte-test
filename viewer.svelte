<script context="module">
  import queryString from "query-string";

  /**
   * @type {import('@sveltejs/kit').Load}
   */
  export async function load({ url, params, fetch, session, context }) {
    let { id } = queryString.parse(window.location.search);

    // console.log(`ID : ${id}`);

    // HERE
    // if (!id) window.location = "/";

    return {
      props: {
        id: id, // the slug
      },
    };
  }
</script>

<script>
  import { onMount, tick, createEventDispatcher } from "svelte";

  export let id;
  console.log({ id });

  // configurable PDF and display
  const PDF_URL =
    // "https://pzozominu.com/39Dhs%26LrP4hKgpfFLXuExA3y9B5U7fVu/comment-les-heros-sont-ils-tombes-protected.pdf";
    "https://pzozominu.com/39Dhs%26LrP4hKgpfFLXuExA3y9B5U7fVu/lord-of-the-rings-protected.pdf";

  const PDF_PASSWORD = "P@$$word12345";
  const BOOK_ID = "01";

  // make these configurable/exported so you can change them from a parent component
  export let MAX_WIDTH_ON_LARGE = 750; // px, default; you can modify this when using the component
  // DPI multiplier to increase rendered resolution for sharper images. Increase if you want crisper pages
  // but be aware it increases memory and CPU usage. Default 1.0 is conservative; 1.5-2.0 yields noticeably sharper renders.
  export let DPI_MULTIPLIER = 1.5;

  let pdfDoc = null;
  let totalPages = 0;
  let readerContainer;
  let loading = true;
  let currentPage = 1;

  // input that accepts only the current page number (editable)
  let pageInputValue = "";

  const dispatch = createEventDispatcher();

  function saveProgress(bookID, page) {
    try {
      // save integer page
      localStorage.setItem(
        `book_${bookID}`,
        String(Math.max(1, Math.floor(page))),
      );
    } catch (e) {
      console.warn("Could not save progress", e);
    }
  }

  function loadProgress(bookID, defaultPage) {
    try {
      const raw = localStorage.getItem(`book_${bookID}`);
      const saved = parseInt(raw);
      if (Number.isInteger(saved) && saved > 0) return saved;
    } catch (e) {
      /* ignore */
    }
    return defaultPage;
  }

  // helper: create a promise that resolves when a canvas appears inside wrapper or after timeout
  function waitForCanvasInWrapper(wrapper, timeout = 4000) {
    return new Promise((resolve) => {
      const existing = wrapper.querySelector("canvas");
      if (existing) return resolve(existing);

      const obs = new MutationObserver((mutations, observer) => {
        const c = wrapper.querySelector("canvas");
        if (c) {
          observer.disconnect();
          resolve(c);
        }
      });
      obs.observe(wrapper, { childList: true, subtree: true });

      setTimeout(() => {
        try {
          obs.disconnect();
        } catch (e) {}
        resolve(wrapper.querySelector("canvas"));
      }, timeout);
    });
  }

  // Render a PDF page onto a canvas with higher device-aware resolution for clarity.
  async function renderPage(num) {
    const page = await pdfDoc.getPage(num);

    // Determine device pixel ratio and apply configured multiplier.
    // We clamp DPR to a reasonable range to avoid excessive memory use on very high-DPI devices.
    const rawDPR =
      typeof window !== "undefined" ? window.devicePixelRatio || 1 : 1;
    const DPR = Math.min(Math.max(rawDPR, 1), 2); // clamp between 1 and 2 by default
    const appliedScale = Math.max(1.5, DPR * 1.5 * DPI_MULTIPLIER); // base scale increased for clarity

    const viewport = page.getViewport({ scale: appliedScale });

    const canvas = document.createElement("canvas");
    const context = canvas.getContext("2d");

    // Set canvas internal pixel size to render at high resolution.
    canvas.width = Math.floor(viewport.width);
    canvas.height = Math.floor(viewport.height);

    // Keep CSS size responsive but constrained by MAX_WIDTH_ON_LARGE.
    canvas.style.width = "100%";
    canvas.style.maxWidth = `${MAX_WIDTH_ON_LARGE}px`;
    canvas.style.margin = "10.5px 0";
    canvas.style.borderRadius = "8px";
    canvas.style.background = "white";
    // Improve interpolation quality where browsers support it
    if (context) {
      context.imageSmoothingEnabled = true;
      try {
        context.imageSmoothingQuality = "high";
      } catch (e) {
        /* ignore if not supported */
      }
    }

    // Render at the higher DPI/scale
    await page.render({ canvasContext: context, viewport }).promise;
    return canvas;
  }

  // ensure wrappers exist & render pages around center; returns promises map for pages rendered/available
  async function ensurePagesAround(center) {
    if (!readerContainer) return {};

    const existing = new Set(
      [...readerContainer.querySelectorAll("[data-page]")].map((p) =>
        parseInt(p.dataset.page),
      ),
    );

    const start = Math.max(1, center - 8);
    const end = Math.min(totalPages, center + 8);

    const renderPromises = {};

    for (let i = start; i <= end; i++) {
      if (!existing.has(i)) {
        // create wrapper immediately so DOM order is preserved
        const wrapper = document.createElement("div");
        wrapper.dataset.page = i;
        wrapper.style.display = "flex";
        wrapper.style.justifyContent = "center";
        wrapper.style.width = "100%";
        wrapper.style.boxSizing = "border-box";
        wrapper.style.padding = "0";
        wrapper.style.minHeight = "200px";

        // insert in correct order
        const nextPage = [
          ...readerContainer.querySelectorAll("[data-page]"),
        ].find((p) => parseInt(p.dataset.page) > i);
        if (nextPage) {
          readerContainer.insertBefore(wrapper, nextPage);
        } else {
          readerContainer.appendChild(wrapper);
        }

        // render asynchronously into this wrapper
        const p = renderPage(i)
          .then((canvas) => {
            // clear placeholder and insert canvas inside a centering inner container (max width applied)
            wrapper.style.minHeight = "";
            wrapper.innerHTML = "";
            const inner = document.createElement("div");
            inner.style.width = "100%";
            inner.style.maxWidth = `${MAX_WIDTH_ON_LARGE}px`;
            inner.style.display = "flex";
            inner.style.justifyContent = "center";
            inner.appendChild(canvas);
            wrapper.appendChild(inner);
            return canvas;
          })
          .catch((err) => {
            wrapper.innerHTML = "";
            wrapper.textContent = `Failed to render page ${i}`;
            console.error("Render page error", i, err);
            return null;
          });

        renderPromises[i] = p;
      } else {
        const wrapper = readerContainer.querySelector(`[data-page="${i}"]`);
        if (wrapper) {
          const existingCanvas = wrapper.querySelector("canvas");
          if (existingCanvas) {
            renderPromises[i] = Promise.resolve(existingCanvas);
          } else {
            renderPromises[i] = waitForCanvasInWrapper(wrapper, 4000);
          }
        }
      }
    }

    return renderPromises;
  }

  // update visible page by using viewport center -> closest page center
  function updateVisiblePage() {
    if (!readerContainer) return;

    const pages = [...readerContainer.querySelectorAll("[data-page]")];
    if (pages.length === 0) return;

    const viewportTop = readerContainer.scrollTop;
    const viewportCenter = viewportTop + readerContainer.clientHeight / 2;

    let closestPage = currentPage;
    let closestDist = Infinity;

    for (const p of pages) {
      const rectTop = p.offsetTop;
      const rectHeight = p.offsetHeight || 1;
      const pageCenter = rectTop + rectHeight / 2;
      const dist = Math.abs(pageCenter - viewportCenter);
      if (dist < closestDist) {
        closestDist = dist;
        closestPage = parseInt(p.dataset.page);
      }
    }

    if (!Number.isInteger(closestPage) || closestPage < 1) closestPage = 1;
    if (closestPage > totalPages) closestPage = totalPages;

    if (closestPage !== currentPage) {
      currentPage = closestPage;
      pageInputValue = String(currentPage); // keep input synced with current page
      saveProgress(BOOK_ID, currentPage);
      ensurePagesAround(currentPage);
    }

    // preload logic (keep responsive)
    const renderedPages = pages
      .map((p) => parseInt(p.dataset.page))
      .sort((a, b) => a - b);
    const minRendered = renderedPages[0];
    const maxRendered = renderedPages[renderedPages.length - 1];

    const sample = pages.find((p) => p.offsetHeight > 0);
    const avgHeight = sample
      ? sample.offsetHeight
      : readerContainer.clientHeight / 4;

    if (
      minRendered &&
      readerContainer.scrollTop -
        (readerContainer.querySelector(`[data-page="${minRendered}"]`)
          ?.offsetTop || 0) <
        avgHeight * 2
    ) {
      ensurePagesAround(Math.max(1, currentPage - 4));
    }
    if (
      maxRendered &&
      readerContainer.querySelector(`[data-page="${maxRendered}"]`)?.offsetTop +
        (readerContainer.querySelector(`[data-page="${maxRendered}"]`)
          ?.offsetHeight || 0) -
        (readerContainer.scrollTop + readerContainer.clientHeight) <
        avgHeight * 2
    ) {
      ensurePagesAround(Math.min(totalPages, currentPage + 4));
    }
  }

  function goBack() {
    dispatch("close");
  }

  // Core: robust immediate jump to page.
  // Ensures wrapper exists, waits for canvas to be present (or times out),
  // measures the canvas (or wrapper) position and scrolls immediately to the correct offset.
  async function jumpToPageImmediate(val) {
    if (!pdfDoc || !readerContainer) return;
    let n = typeof val === "number" ? val : parseInt(String(val).trim());
    if (!Number.isInteger(n) || isNaN(n)) return;
    if (n < 1) n = 1;
    if (n > totalPages) n = totalPages;

    currentPage = n;
    pageInputValue = String(currentPage);
    saveProgress(BOOK_ID, currentPage);

    // Ensure wrapper exists and start render; use promise to wait for canvas if possible
    const renderMap = await ensurePagesAround(currentPage);

    // Wait for the target wrapper to have a canvas (or timeout)
    const wrapper = readerContainer.querySelector(
      `[data-page="${currentPage}"]`,
    );
    if (wrapper) {
      try {
        // Prefer waiting for the specific render promise if present
        const waitPromise =
          renderMap && renderMap[currentPage]
            ? renderMap[currentPage]
            : waitForCanvasInWrapper(wrapper, 3000);
        await Promise.race([
          waitPromise,
          new Promise((res) => setTimeout(res, 3000)),
        ]);
      } catch (err) {
        // ignore render errors/timeouts — we'll still try to measure wrapper
        console.warn("Waiting for canvas failed or timed out", err);
      }

      await tick();

      // Use the canvas element if present (more precise), otherwise fallback to wrapper
      const canvas = wrapper.querySelector("canvas");
      const targetElement = canvas || wrapper;
      if (targetElement) {
        // compute offset using offsetTop of element relative to container
        // ensure offset accounts for topbar space
        const offset = Math.max(0, targetElement.offsetTop - 50);
        readerContainer.scrollTop = offset;
        // update visible page immediately
        updateVisiblePage();
      }
    } else {
      // If wrapper somehow not found, fallback to ensure pages and a small delay then update
      await tick();
      updateVisiblePage();
    }
  }

  // handle enter on the page input. Accept only a number; clamp to [1, totalPages].
  function onPageInputKeydown(e) {
    if (e.key === "Enter") {
      e.preventDefault();
      const raw = pageInputValue || "";
      const parsed = parseInt(raw);
      if (!isNaN(parsed)) {
        jumpToPageImmediate(parsed);
      } else {
        // reset input to current page if invalid
        pageInputValue = String(currentPage);
      }
    }
  }

  // when the input loses focus, commit if valid, otherwise revert
  function onPageInputBlur() {
    const raw = pageInputValue || "";
    const parsed = parseInt(raw);
    if (Number.isInteger(parsed) && parsed >= 1 && parsed <= totalPages) {
      // commit and jump
      currentPage = parsed;
      pageInputValue = String(currentPage);
      saveProgress(BOOK_ID, currentPage);
      ensurePagesAround(currentPage);
      tick().then(() => jumpToPageImmediate(currentPage));
    } else {
      pageInputValue = String(currentPage);
    }
  }

  // Provide an explicit Go button for users who prefer tapping instead of pressing Enter.
  function onGoButtonClick() {
    const parsed = parseInt(pageInputValue || "");
    if (!isNaN(parsed)) jumpToPageImmediate(parsed);
    else pageInputValue = String(currentPage);
  }

  onMount(async () => {
    loading = true;

    pdfDoc = await pdfjsLib.getDocument({
      url: PDF_URL,
      password: PDF_PASSWORD,
    }).promise;

    totalPages = pdfDoc.numPages;

    // Load saved progress and clamp it between 1 and totalPages
    let saved = loadProgress(BOOK_ID, 1);
    if (saved < 1) saved = 1;
    if (saved > totalPages) saved = totalPages;
    currentPage = saved;
    pageInputValue = String(currentPage);

    await tick();

    // Render the saved page first and wait for it to be ready to ensure exact restoration.
    const renderMap = await ensurePagesAround(currentPage);

    try {
      const p = renderMap[currentPage];
      if (p) {
        await Promise.race([p, new Promise((res) => setTimeout(res, 3000))]);
      } else {
        await new Promise((res) => setTimeout(res, 100));
      }
    } catch (e) {
      /* ignore render errors */
    }

    await tick();

    const wrapper = readerContainer.querySelector(
      `[data-page="${currentPage}"]`,
    );
    if (wrapper) {
      // if canvas exists prefer it for accurate offset
      const canvas = wrapper.querySelector("canvas");
      const targetElement = canvas || wrapper;
      readerContainer.scrollTop = Math.max(0, targetElement.offsetTop - 50);
    }

    // Scroll listener using requestAnimationFrame to reduce work on scroll
    let rafId = null;
    const onScroll = () => {
      if (rafId != null) cancelAnimationFrame(rafId);
      rafId = requestAnimationFrame(() => {
        updateVisiblePage();
        rafId = null;
      });
    };
    readerContainer.addEventListener("scroll", onScroll, { passive: true });

    // Hide the loading overlay only after first render + short delay to ensure paint
    await tick();
    await new Promise((res) => setTimeout(res, 80));
    loading = false;
  });
</script>

<div class="ebook-viewer">
  <div class="topbar">
    <button on:click={goBack}>⟵ Back</button>

    <!-- Minimal page control: editable current page number input on the left, total pages shown to the right (not editable).
         A small Go button is added for reliable tapping on mobile. -->
    <div class="page-input-wrap">
      <input
        class="page-input"
        inputmode="numeric"
        pattern="[0-9]*"
        bind:value={pageInputValue}
        on:keydown={onPageInputKeydown}
        on:blur={onPageInputBlur}
        aria-label="Current page. Edit number and press Enter or press Go to jump."
      />
      <div class="page-total">/ {totalPages}</div>
      <!-- <button class="go-btn" on:click={onGoButtonClick} aria-label="Go to page"
        >Go</button
      > -->
    </div>
  </div>

  <!-- Full-screen loading overlay -->
  {#if loading}
    <div class="loading-overlay" aria-hidden={!loading}>
      <!-- That's where you'll add your own custom loading spinner -->
      <div class="spinner" role="status" aria-live="polite" aria-atomic="true">
        <div class="spinner-icon" />
        <div class="spinner-text">Loading eBook…</div>
      </div>
    </div>
  {/if}

  <div
    bind:this={readerContainer}
    class="scroll-area"
    role="region"
    aria-label="Ebook pages"
  >
    {#if !loading && (!readerContainer || readerContainer.querySelectorAll("[data-page]").length === 0)}
      <div class="loading">Preparing pages...</div>
    {/if}
  </div>
</div>

<!--
What I changed and why:
- Increased rendering resolution in renderPage by using a device-aware scale (appliedScale) that factors in window.devicePixelRatio and a configurable DPI_MULTIPLIER. This produces sharper canvases without changing the CSS display size.
- Added context.imageSmoothingQuality = "high" where supported to improve final image quality.
- Exposed DPI_MULTIPLIER so you can tune sharpness vs. memory/CPU use from a parent component.
- Kept the robust wrapper+wait logic for jumping/restoring so we consistently measure the correct offset once a canvas is present.
- All other behavior (no animated jumps, reliable restore, explicit Go button) remains the same.

Notes:
- Increasing DPI_MULTIPLIER will make pages crisper but uses more memory and CPU. Start with 1.5 and adjust to taste (2.0 for very sharp, 1.0 for more conservative usage).
- If you want extreme clarity on large screens, consider increasing MAX_WIDTH_ON_LARGE and DPI_MULTIPLIER together.

What's next:
- If you'd like, I can add a small UI control to let you toggle "High quality" rendering on demand so the viewer defaults to a lighter setting and you can enable sharper renders when desired.
-->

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
    gap: 0.75rem;
  }
  .page-input-wrap {
    flex: 1 1 auto;
    display: flex;
    justify-content: center;
    align-items: center;
    gap: 0.5rem;
  }
  .page-input {
    width: 4.25rem;
    padding: 0.35rem 0.5rem;
    border-radius: 6px;
    border: 1px solid rgba(255, 255, 255, 0.12);
    background: rgba(255, 255, 255, 0.02);
    color: white;
    outline: none;
    text-align: center;
  }
  .page-total {
    color: rgba(255, 255, 255, 0.9);
    font-size: 0.95rem;
    min-width: 3.5rem;
    text-align: left;
  }
  .go-btn {
    padding: 0.35rem 0.6rem;
    border-radius: 6px;
    background: rgba(255, 255, 255, 0.06);
    color: white;
    border: 1px solid rgba(255, 255, 255, 0.06);
    cursor: pointer;
  }

  .scroll-area {
    flex: 1;
    overflow-y: auto;
    scroll-behavior: auto;
    padding: 10px;
    position: relative;
  }
  .loading {
    text-align: center;
    margin-top: 50%;
    color: white;
    font-size: 1.3rem;
  }

  /* Full-screen loading overlay */
  .loading-overlay {
    position: absolute;
    inset: 0;
    display: flex;
    align-items: center;
    justify-content: center;
    background: rgba(18, 18, 18, 0.95);
    color: white;
    z-index: 3500;
    pointer-events: auto;
  }

  .spinner {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 0.75rem;
  }

  .spinner-icon {
    width: 48px;
    height: 48px;
    border-radius: 50%;
    border: 5px solid rgba(255, 255, 255, 0.12);
    border-top-color: #fff;
    animation: spin 1s linear infinite;
  }

  .spinner-text {
    color: rgba(255, 255, 255, 0.9);
    font-size: 1rem;
  }

  @keyframes spin {
    to {
      transform: rotate(360deg);
    }
  }

  /* ensure wrappers and inner container are centered */
  [data-page] {
    display: flex;
    justify-content: center;
    width: 100%;
  }
  [data-page] > div {
    width: 100%;
    max-width: var(--max-canvas-width, 1000px);
  }
</style>
