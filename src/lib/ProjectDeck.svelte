<script>
  import Card from './Card.svelte';
  import Placeholder from './Placeholder.svelte';

  let { title, items, ui } = $props();

  const DEAL_STEP_MS = 320;
  const reducedMotion = matchMedia('(prefers-reduced-motion: reduce)').matches;

  let deck = $state();
  let slots = $state([]);
  let offsets = $state([]);
  let dealt = $state(reducedMotion);
  let busy = $state(false);

  function measure() {
    const target = deck.getBoundingClientRect();
    offsets = slots.map((slot, index) => {
      const box = slot.getBoundingClientRect();
      const scale = target.width / box.width;
      const lift = (items.length - 1 - index) * 3;
      const dx = target.left + target.width / 2 - (box.left + box.width / 2) - lift;
      const dy = target.top + target.height / 2 - (box.top + box.width * (88 / 63) / 2) - lift;
      return `translate(${dx}px, ${dy}px) scale(${scale}) rotateZ(${(index % 2 ? 1 : -1) * (2 + index)}deg) rotateY(180deg)`;
    });
  }

  function dealWhenVisible(node) {
    if (reducedMotion) return;
    measure();
    const observer = new IntersectionObserver(
      ([entry]) => {
        if (!entry.isIntersecting) return;
        observer.disconnect();
        dealt = true;
      },
      { threshold: 0.35 }
    );
    observer.observe(node);
    const resize = () => dealt || measure();
    addEventListener('resize', resize);
    return { destroy: () => (observer.disconnect(), removeEventListener('resize', resize)) };
  }

  function dealAgain() {
    if (reducedMotion || busy) return;
    busy = true;
    dealt = false;
    requestAnimationFrame(measure);
    setTimeout(() => {
      dealt = true;
      busy = false;
    }, 700 + items.length * DEAL_STEP_MS);
  }
</script>

<section id="projects" use:dealWhenVisible>
  <h2>{title}</h2>
  <div class="table" class:dealt>
    <div class="pile-spot">
      <button class="pile" bind:this={deck} onclick={dealAgain} aria-label={ui.deal} title={ui.deal} disabled={busy}>
        <span class="back-art"></span>
      </button>
      <span class="hint">{ui.deal}</span>
    </div>

    <ul class="slots" aria-label={ui.deck}>
      {#each items as project, index (project.title)}
        <li class="slot" bind:this={slots[index]} style:--delay="{index * DEAL_STEP_MS}ms">
          <div class="flip" style:transform={dealt ? 'none' : offsets[index]}>
            <div class="face front">
              <Card title={project.title} kind={project.kind} pt={project.status} tone={project.tone} icon={project.icon} footer={project.href.replace('https://', '')}>
                {#snippet art()}<Placeholder label={project.title} src={project.photo} position="left top" />{/snippet}
                {project.text}
              </Card>
            </div>
            <div class="face back" aria-hidden="true"><span class="back-art"></span></div>
          </div>
          <div class="details">
            <div class="tech">
              {#each project.tech as name}<span class="chip">{name}</span>{/each}
            </div>
            <a class="visit" href={project.href} target="_blank" rel="noopener">{ui.visit} {project.title} ↗</a>
          </div>
        </li>
      {/each}
    </ul>
  </div>
</section>

<style>
  .table {
    display: grid;
    grid-template-columns: 9rem 1fr;
    gap: 2.5rem;
    align-items: start;
  }
  .pile-spot {
    display: grid;
    justify-items: center;
    gap: 0.6rem;
  }
  .pile {
    width: 100%;
    aspect-ratio: 63 / 88;
    padding: 0;
    border: 2px dashed rgb(var(--glow) / 0.35);
    border-radius: 1rem;
    background: transparent;
    cursor: pointer;
    opacity: 0.6;
    transition: opacity 0.3s, transform 0.3s;
  }
  .pile .back-art {
    opacity: 0;
    transition: opacity 0.4s;
  }
  .dealt .pile .back-art {
    opacity: 0.35;
  }
  .pile:hover:not(:disabled) {
    opacity: 1;
    transform: translateY(-4px) rotate(-2deg);
  }
  .hint {
    color: var(--muted);
    font-size: 0.75rem;
    text-align: center;
  }
  .slots {
    list-style: none;
    padding: 0;
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(min(100%, 240px), 280px));
    justify-content: center;
    gap: 2rem;
  }
  .slot {
    perspective: 1400px;
  }
  .flip {
    position: relative;
    transform-style: preserve-3d;
    transform-origin: center;
    transition: transform 0.75s cubic-bezier(0.22, 1, 0.36, 1);
  }
  .dealt .flip {
    transition-delay: var(--delay);
  }
  .face {
    backface-visibility: hidden;
  }
  .back {
    position: absolute;
    inset: 0;
    transform: rotateY(180deg);
  }
  .back-art {
    display: block;
    width: 100%;
    height: 100%;
    border-radius: 1rem;
    border: 0.45rem solid #151110;
    background:
      radial-gradient(ellipse 34% 26% at 50% 50%, var(--accent-2) 0 58%, transparent 61%),
      radial-gradient(ellipse 44% 34% at 50% 50%, #151110 0 70%, transparent 72%),
      repeating-linear-gradient(45deg, rgb(255 255 255 / 0.06) 0 6px, transparent 6px 12px),
      linear-gradient(160deg, var(--accent), color-mix(in srgb, var(--accent) 45%, #000));
    box-shadow: 0 10px 24px rgb(0 0 0 / 0.25);
  }
  .details {
    display: grid;
    gap: 0.75rem;
    margin-top: 1rem;
    opacity: 0;
    transform: translateY(8px);
    transition: opacity 0.4s, transform 0.4s;
  }
  .dealt .details {
    opacity: 1;
    transform: none;
    transition-delay: calc(var(--delay) + 0.6s);
  }
  .tech {
    display: flex;
    flex-wrap: wrap;
    gap: 0.4rem;
  }
  .visit {
    justify-self: start;
    color: var(--accent);
    font-weight: 500;
    text-decoration: none;
  }
  .visit:hover {
    text-decoration: underline;
  }
  @media (max-width: 640px) {
    .table {
      grid-template-columns: 1fr;
      gap: 1.5rem;
    }
    .pile-spot {
      position: static;
      width: 7rem;
      justify-self: center;
    }
  }
  @media (prefers-reduced-motion: reduce) {
    .flip,
    .details {
      transition: none;
    }
  }
</style>
