<section class="hero">
  <div class="hero-card">
    <span class="eyebrow">Specialty Coffee &amp; Kitchen</span>
    <h1>Sajian Harian &amp; Manajemen Stok Kafe</h1>
    <p class="lead">
      Jelajahi kurasi kopi, minuman non-kopi, dan camilan segar kami secara real-time,
      atau kelola ketersediaan stok langsung melalui panel admin.
    </p>
    <div class="hero-actions">
      <a href="/menu" class="btn-primary">Lihat Katalog Menu</a>
      <a href="/admin/menu" class="btn-secondary">Panel Admin</a>
    </div>

    <div class="hero-highlights">
      <div class="highlight-item">
        <span class="hl-dot"></span>
        <span>Katalog &amp; Stok Real-Time</span>
      </div>
      <div class="highlight-item">
        <span class="hl-dot"></span>
        <span>Filter Kategori Instan</span>
      </div>
      <div class="highlight-item">
        <span class="hl-dot"></span>
        <span>Fallback Mode Offline</span>
      </div>
    </div>
  </div>
</section>

<style>
  .hero {
    padding: 2.2rem 0 1rem;
  }

  .hero-card {
    position: relative;
    padding: clamp(2rem, 5vw, 3.8rem);
    border-radius: var(--radius-lg);
    background:
      radial-gradient(circle at 90% 15%, rgba(185, 98, 56, 0.14), transparent 42%),
      radial-gradient(circle at 12% 90%, rgba(29, 107, 77, 0.09), transparent 40%),
      var(--surface-solid);
    border: 1px solid var(--border);
    box-shadow: var(--shadow-lg);
    overflow: hidden;
  }

  .eyebrow {
    display: inline-block;
    font-size: 0.76rem;
    font-weight: 700;
    letter-spacing: 0.12em;
    text-transform: uppercase;
    color: var(--caramel);
    background: var(--caramel-soft);
    padding: 0.38rem 0.85rem;
    border-radius: 999px;
    margin-bottom: 1.2rem;
  }

  h1 {
    font-size: clamp(2rem, 4.4vw, 3.25rem);
    line-height: 1.12;
    max-width: 16ch;
    margin-bottom: 1rem;
  }

  .lead {
    margin: 0 0 2rem;
    max-width: 56ch;
    font-size: 1.05rem;
    line-height: 1.65;
    color: var(--text-muted);
  }

  .hero-actions {
    display: flex;
    flex-wrap: wrap;
    gap: 0.85rem;
    margin-bottom: 2.25rem;
  }

  .hero-highlights {
    display: flex;
    flex-wrap: wrap;
    gap: 1rem 1.8rem;
    padding-top: 1.4rem;
    border-top: 1px dashed var(--border);
  }

  .highlight-item {
    display: inline-flex;
    align-items: center;
    gap: 0.55rem;
    font-size: 0.88rem;
    font-weight: 600;
    color: var(--text-muted);
  }

  .hl-dot {
    width: 8px;
    height: 8px;
    border-radius: 50%;
    background: var(--caramel);
  }
</style>
