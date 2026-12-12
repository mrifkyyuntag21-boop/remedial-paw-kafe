<script lang="ts">
  import type { Menu } from "#lib/api.ts";

  let { menu }: { menu: Menu } = $props();
  const tersedia = $derived(menu.stok > 0);
</script>

<article class="kartu-menu" class:tersedia class:habis={!tersedia}>
  <div class="atas">
    <span class="kategori">{menu.kategori}</span>
    <span class="badge">
      <span class="indikator"></span>
      {tersedia ? `Stok ${menu.stok}` : "Habis"}
    </span>
  </div>

  <h3>{menu.nama}</h3>

  <div class="bawah">
    <p class="harga">Rp {menu.harga.toLocaleString("id-ID")}</p>
    <span class="ket">{tersedia ? "Tersedia" : "Kosong"}</span>
  </div>
</article>

<style>
  .kartu-menu {
    position: relative;
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    gap: 1.05rem;
    padding: 1.25rem 1.3rem;
    border-radius: var(--radius-md);
    background: var(--surface-solid);
    border: 1px solid var(--border);
    box-shadow: var(--shadow-sm);
    transition: transform 0.2s ease, box-shadow 0.2s ease, border-color 0.2s ease;
    overflow: hidden;
  }

  .kartu-menu::before {
    content: "";
    position: absolute;
    inset: 0 auto 0 0;
    width: 4px;
    background: var(--sage);
    opacity: 0.85;
  }

  .kartu-menu.tersedia:hover {
    transform: translateY(-3px);
    box-shadow: var(--shadow-md);
    border-color: var(--sage-border);
  }

  .kartu-menu.habis {
    background: #fbf8f4;
    border-color: #e9ded4;
    opacity: 0.86;
  }

  .kartu-menu.habis::before {
    background: var(--rose);
    opacity: 0.65;
  }

  .atas {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 0.75rem;
  }

  .kategori {
    font-size: 0.72rem;
    font-weight: 700;
    letter-spacing: 0.08em;
    text-transform: uppercase;
    color: var(--caramel);
    background: var(--caramel-soft);
    padding: 0.28rem 0.65rem;
    border-radius: 999px;
  }

  .badge {
    display: inline-flex;
    align-items: center;
    gap: 0.4rem;
    font-size: 0.76rem;
    font-weight: 600;
    padding: 0.26rem 0.65rem;
    border-radius: 999px;
  }

  .tersedia .badge {
    color: var(--sage);
    background: var(--sage-bg);
    border: 1px solid var(--sage-border);
  }

  .habis .badge {
    color: var(--rose);
    background: var(--rose-bg);
    border: 1px solid var(--rose-border);
  }

  .indikator {
    width: 7px;
    height: 7px;
    border-radius: 50%;
    background: currentColor;
  }

  h3 {
    font-size: 1.18rem;
    line-height: 1.3;
    color: var(--espresso);
  }

  .habis h3 {
    color: var(--text-muted);
  }

  .bawah {
    display: flex;
    align-items: baseline;
    justify-content: space-between;
    padding-top: 0.8rem;
    border-top: 1px dashed var(--border);
  }

  .harga {
    margin: 0;
    font-size: 1.05rem;
    font-weight: 700;
    color: var(--espresso);
  }

  .ket {
    font-size: 0.78rem;
    font-weight: 600;
  }

  .tersedia .ket {
    color: var(--sage);
  }

  .habis .ket {
    color: var(--rose);
  }
</style>
