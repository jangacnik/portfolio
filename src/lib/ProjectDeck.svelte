<script>
  import Card from './Card.svelte';
  import Placeholder from './Placeholder.svelte';

  let { title, items, ui } = $props();

  const bean = ['M5.64 18.36A9 5.5 -45 0 1 18.36 5.64A9 5.5 -45 0 1 5.64 18.36z', 'M7 17c4-1 3-4 5-5s1-4 5-5'];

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

{#snippet cardBack()}
  <span class="back-art">
    <span class="back-oval"><svg viewBox="0 0 24 24" aria-hidden="true">{#each bean as d}<path {d} />{/each}</svg></span>
  </span>
{/snippet}

<section id="projects" use:dealWhenVisible>
  <h2>{title}</h2>
  <div class="table" class:dealt>
    <div class="pile-spot">
      <button class="pile" bind:this={deck} onclick={dealAgain} aria-label={ui.deal} title={ui.deal} disabled={busy}>
        {@render cardBack()}
      </button>
      <span class="hint">{ui.deal}</span>
    </div>

    <ul class="slots" aria-label={ui.deck}>
      {#each items as project, index (project.title)}
        <li class="slot" bind:this={slots[index]} style:--delay="{index * DEAL_STEP_MS}ms">
          <div class="flip" style:transform={dealt ? 'none' : offsets[index]}>
            <div class="face front">
              <Card title={project.title} kind={project.kind} pt={project.status} tone={project.tone} icon={project.icon} footer={project.footer ?? project.href.replace('https://', '')}>
                {#snippet art()}
                  {#if project.photo}<Placeholder label={project.title} src={project.photo} position="left top" />{:else}<div class="plain-art"></div>{/if}
                {/snippet}
                {project.text}
              </Card>
            </div>
            <div class="face back" aria-hidden="true">{@render cardBack()}</div>
          </div>
          <div class="details">
            <div class="tech">
              {#each project.tech as name}<span class="chip">{name}</span>{/each}
            </div>
            {#if project.href}<a class="visit" href={project.href} target="_blank" rel="noopener">{ui.visit} {project.title} ↗</a>{/if}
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
    display: grid;
    place-items: center;
    background: linear-gradient(160deg, #d2ae55, color-mix(in srgb, #d2ae55 70%, #8a6a1e));
    box-shadow: 0 10px 24px rgb(0 0 0 / 0.25);
  }
  /* Same gold frame and coffee bean as the profile card in the hero. */
  .back-oval {
    display: grid;
    place-items: center;
    width: 62%;
    aspect-ratio: 3 / 4;
    border: 2px solid #8a6a1e;
    border-radius: 50%;
    background: radial-gradient(circle at 40% 35%, #f7eecf, #f0e4bc 70%);
    box-shadow: inset 0 0 0 4px color-mix(in srgb, #d2ae55 60%, #fff);
  }
  .back-oval svg {
    width: 55%;
    fill: none;
    stroke: #8a6a1e;
    stroke-width: 1.6;
    stroke-linecap: round;
    stroke-linejoin: round;
  }
  .plain-art {
    width: 100%;
    height: 100%;
    background:
      radial-gradient(ellipse at 30% 25%, rgb(255 236 200 / 0.18), transparent 60%),
      linear-gradient(150deg, #8b5e3c, #5a3a22 60%, #3d2716);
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
