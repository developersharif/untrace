<script>
  import { onMount } from "svelte";
  import Icon from "./Icon.svelte";
  import photo from "../assets/demo-photo.svg";

  /*
   * One clock drives the whole explainer, so Pause freezes every part of it
   * at once and nothing drifts out of sync between loops. Times are ms into
   * the loop.
   */
  const SCAN_AT = 1200;
  const SCAN_MS = 1800;
  const STRIP_AT = 3300;
  const CLEAN_AT = 5300;
  const LOOP_MS = 8800;
  const ROW_GAP = 300;

  const SIZE_BEFORE = 4.21;
  const SIZE_AFTER = 3.96;

  const fields = [
    { icon: "pin", label: "Location", value: "46.5583° N, 8.5612° E" },
    { icon: "camera", label: "Camera", value: "iPhone 15 Pro" },
    { icon: "clock", label: "Taken", value: "12 Mar 2026, 19:42" },
    { icon: "shield", label: "Credentials", value: "C2PA manifest, signed" },
    { icon: "sparkle", label: "AI tag", value: "Generative fill" },
  ];

  const steps = [
    { label: "Scan the file", from: 0, to: STRIP_AT },
    { label: "Remove tags", from: STRIP_AT, to: CLEAN_AT },
    { label: "Clean copy", from: CLEAN_AT, to: LOOP_MS },
  ];

  const clamp = (n) => Math.min(1, Math.max(0, n));
  const easeOut = (n) => 1 - Math.pow(1 - n, 3);

  let figure;
  let t = 0;
  let paused = false;
  let onScreen = true;
  let reduced = false;
  let raf = 0;
  let last = 0;

  // Reduced motion: a still of the finished state, which carries the message.
  $: clock = reduced ? LOOP_MS - 1 : t;

  $: phase =
    clock >= CLEAN_AT ? "clean" : clock >= STRIP_AT ? "strip" : clock >= SCAN_AT ? "scan" : "original";

  $: status = {
    original: { text: "Original", tone: "" },
    scan: { text: "Scanning", tone: "info" },
    strip: { text: "Removing", tone: "warn" },
    clean: { text: "Clean", tone: "ok" },
  }[phase];

  $: beam = easeOut(clamp((clock - SCAN_AT) / SCAN_MS));
  $: beamOn = clock >= SCAN_AT && clock < SCAN_AT + SCAN_MS + 200;

  $: size = SIZE_BEFORE - (SIZE_BEFORE - SIZE_AFTER) * easeOut(clamp((clock - STRIP_AT - 200) / 1700));
  $: filename = phase === "clean" ? "IMG_4821-cleaned.jpg" : "IMG_4821.jpg";

  function rowState(i, now) {
    if (now >= STRIP_AT + 200 + i * ROW_GAP) return "removed";
    if (now >= SCAN_AT + 300 + i * ROW_GAP) return "found";
    return "";
  }

  function progress(step, now) {
    return clamp((now - step.from) / (step.to - step.from));
  }

  function frame(now) {
    if (last) t = (t + Math.min(now - last, 100)) % LOOP_MS;
    last = now;
    raf = requestAnimationFrame(frame);
  }

  function sync() {
    const run = !paused && onScreen && !reduced;
    if (run && !raf) {
      last = 0;
      raf = requestAnimationFrame(frame);
    } else if (!run && raf) {
      cancelAnimationFrame(raf);
      raf = 0;
    }
  }

  $: paused, onScreen, reduced, sync();

  onMount(() => {
    const motion = window.matchMedia("(prefers-reduced-motion: reduce)");
    const onMotion = () => (reduced = motion.matches);
    onMotion();
    motion.addEventListener("change", onMotion);

    const observer = new IntersectionObserver(([entry]) => (onScreen = entry.isIntersecting));
    observer.observe(figure);

    return () => {
      motion.removeEventListener("change", onMotion);
      observer.disconnect();
      cancelAnimationFrame(raf);
      raf = 0;
    };
  });
</script>

<figure class="demo" bind:this={figure}>
  <div
    class="viewer"
    class:is-clean={phase === "clean"}
    role="img"
    aria-label="Animation: a landscape photo, IMG_4821.jpg, carries its location, camera, capture time, C2PA content credentials and an AI tool tag. Untrace scans the file, removes each item, and saves a cleaned copy that looks the same."
  >
    <div class="photo">
      <img src={photo} alt="" width="1600" height="1000" decoding="async" />
      <span class="scan" class:on={beamOn} style:transform="translateY({(beam - 1) * 100}%)"></span>
      <span class="pill">
        <span class="status {status.tone}">{status.text}</span>
      </span>
    </div>

    <div class="file">
      <span class="name"><Icon name="image" size="sm" /> {filename}</span>
      <span class="size">{size.toFixed(2)} MB</span>
    </div>

    <ul class="fields">
      {#each fields as field, i}
        <li class="field-row {rowState(i, clock)}">
          <span class="icon"><Icon name={field.icon} size="sm" /></span>
          <span class="label">{field.label}</span>
          <span class="value"><span>{field.value}</span></span>
          <span class="state">
            <span class="status warn is-found">Found</span>
            <span class="status ok is-removed">Removed</span>
          </span>
        </li>
      {/each}
    </ul>
  </div>

  <figcaption>
    <ol class="steps" aria-hidden="true">
      {#each steps as step}
        {@const p = progress(step, clock)}
        <li class:active={p > 0 && p < 1} class:done={p >= 1}>
          <span class="bar" style:--p={p}></span>
          {step.label}
        </li>
      {/each}
    </ol>
    {#if !reduced}
      <button
        type="button"
        class="btn btn-ghost pause"
        aria-label={paused ? "Play animation" : "Pause animation"}
        on:click={() => (paused = !paused)}
      >
        <Icon name={paused ? "play" : "pause"} size="sm" />
        <span class="pause-text">{paused ? "Play" : "Pause"}</span>
      </button>
    {/if}
  </figcaption>
</figure>

<style>
  .demo {
    display: grid;
    gap: var(--space-3);
    width: 100%;
    max-width: calc(var(--space-9) * 6);
  }

  /* Beside the headline the demo is the taller column: give it the same
     breathing room the lede has instead of letting it touch the bar. */
  @media (min-width: 900px) {
    .demo {
      padding-block: var(--space-6);
    }

    .photo {
      aspect-ratio: 2 / 1;
    }
  }

  .viewer {
    overflow: hidden;
    border: var(--border-w) solid var(--border);
    border-radius: var(--radius-lg);
    background: var(--surface);
  }

  /* ---- Photo ---- */
  .photo {
    position: relative;
    overflow: hidden;
    aspect-ratio: 16 / 9;
    border-radius: var(--radius-lg) var(--radius-lg) 0 0;
    background: var(--elevated);
  }

  .photo img {
    display: block;
    width: 100%;
    height: 100%;
    object-fit: cover;
  }

  /* Confirmation frame once the copy is clean. */
  .photo::after {
    content: "";
    position: absolute;
    inset: 0;
    border: calc(var(--border-w) * 2) solid var(--success);
    border-radius: inherit;
    opacity: 0;
    transition: opacity var(--dur-3) var(--ease);
    pointer-events: none;
  }

  .is-clean .photo::after {
    opacity: 1;
  }

  /* The scanned region: a flat tint with the read head on its leading edge. */
  .scan {
    position: absolute;
    inset: 0;
    border-bottom: calc(var(--border-w) * 2) solid var(--accent);
    background: color-mix(in oklab, var(--accent), transparent 84%);
    opacity: 0;
    transition: opacity var(--dur-2) var(--ease);
    will-change: transform;
  }

  .scan.on {
    opacity: 1;
  }

  .pill {
    position: absolute;
    top: var(--space-3);
    left: var(--space-3);
    display: inline-flex;
    padding: var(--space-1) var(--space-3);
    border: var(--border-w) solid var(--border-strong);
    border-radius: var(--radius-full);
    background: var(--bg);
    color: var(--text-2);
  }

  /* ---- File bar ---- */
  .file {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: var(--space-3);
    padding: var(--space-3) var(--space-4);
    border-bottom: var(--border-w) solid var(--border);
    font-family: var(--font-mono);
    font-size: var(--fs-1);
    line-height: var(--lh-1);
  }

  .name {
    display: inline-flex;
    align-items: center;
    gap: var(--space-2);
    min-width: 0;
    overflow: hidden;
    color: var(--text-1);
    white-space: nowrap;
    text-overflow: ellipsis;
  }

  .name :global(svg) {
    flex: none;
    color: var(--text-3);
  }

  .size {
    flex: none;
    color: var(--text-2);
    font-variant-numeric: tabular-nums;
  }

  /* ---- Metadata rows ---- */
  .fields {
    display: grid;
    gap: var(--space-1);
    padding: var(--space-2);
    list-style: none;
  }

  .field-row {
    display: grid;
    grid-template-columns: auto minmax(0, 1fr) auto;
    align-items: center;
    gap: var(--space-3);
    padding: var(--space-1) var(--space-2);
    border-radius: var(--radius-sm);
    font-size: var(--fs-2);
    line-height: var(--lh-2);
    transition: background-color var(--dur-2) var(--ease);
  }

  .icon {
    display: inline-flex;
    color: var(--text-3);
    transition: color var(--dur-2) var(--ease);
  }

  .label {
    display: none;
    color: var(--text-3);
  }

  .value {
    min-width: 0;
    color: var(--text-1);
    font-family: var(--font-mono);
    font-size: var(--fs-1);
    transition: color var(--dur-3) var(--ease);
  }

  .value span {
    position: relative;
    display: inline-block;
    max-width: 100%;
    overflow: hidden;
    white-space: nowrap;
    text-overflow: ellipsis;
    vertical-align: middle;
  }

  /* A strike that draws across the value as it is removed. */
  .value span::after {
    content: "";
    position: absolute;
    inset-inline: 0;
    top: 50%;
    height: var(--border-w);
    background: currentColor;
    transform: scaleX(0);
    transform-origin: left;
    transition: transform var(--dur-3) var(--ease);
  }

  .state {
    display: grid;
    justify-items: end;
    min-width: calc(var(--space-9) * 0.75);
  }

  .state .status {
    grid-area: 1 / 1;
    opacity: 0;
    transition: opacity var(--dur-2) var(--ease);
  }

  .found {
    background: color-mix(in oklab, var(--warning), transparent 90%);
  }

  .found .icon {
    color: var(--warning);
  }

  .found .is-found,
  .removed .is-removed {
    opacity: 1;
  }

  .removed .value {
    color: var(--text-3);
  }

  .removed .value span::after {
    transform: scaleX(1);
  }

  @media (min-width: 560px) {
    .field-row {
      grid-template-columns: auto var(--space-9) minmax(0, 1fr) auto;
    }

    .label {
      display: block;
    }
  }

  /* ---- Steps ---- */
  figcaption {
    display: flex;
    align-items: center;
    gap: var(--space-3);
  }

  .steps {
    flex: 1;
    display: grid;
    grid-template-columns: repeat(3, minmax(0, 1fr));
    gap: var(--space-2);
    list-style: none;
    color: var(--text-3);
    font-size: var(--fs-1);
    line-height: var(--lh-1);
  }

  .steps li {
    display: grid;
    gap: var(--space-2);
    transition: color var(--dur-2) var(--ease);
  }

  .steps li.done {
    color: var(--text-2);
  }

  .steps li.active {
    color: var(--text-1);
  }

  .bar {
    position: relative;
    height: var(--space-1);
    overflow: hidden;
    border-radius: var(--radius-full);
    background: var(--border-strong);
  }

  .bar::after {
    content: "";
    position: absolute;
    inset: 0;
    background: var(--accent);
    transform: scaleX(var(--p));
    transform-origin: left;
  }

  .pause {
    flex: none;
    width: var(--control-h);
    padding: 0;
  }

  .pause-text {
    display: none;
  }

  @media (min-width: 560px) {
    .pause {
      width: auto;
      padding-inline: var(--space-3);
    }

    .pause-text {
      display: inline;
    }
  }
</style>
