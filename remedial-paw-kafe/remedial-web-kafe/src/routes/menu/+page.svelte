<script lang="ts">
  import { invalidateAll } from "$app/navigation";
  import MenuCard from "#lib/MenuCard.svelte";

  let { data } = $props();

  let kataKunci = $state("");
  let kategoriDipilih = $state("Semua");

  const menuTersaring = $derived(
    data.menu.filter((item) => {
      const cocokNama = item.nama
        .toLowerCase()
        .includes(kataKunci.trim().toLowerCase());
      const cocokKategori =
        kategoriDipilih === "Semua" || item.kategori === kategoriDipilih;
      return cocokNama && cocokKategori;
    })
  );
</script>

<div class="page-head">
  <div>
    <h1>Katalog Menu</h1>
    <p class="subtitle">Pilihan sajian kafe yang diperbarui langsung dari dapur.</p>
  </div>

  <div class="status-group">
    <span class="status-pill" class:online={data.dariApi} class:offline={!data.dariApi}>
      <span class="status-dot"></span>
      {data.dariApi ? "Terhubung ke API" : "Fallback Offline (Data Cadangan)"}
    </span>
    <span class="build-pill">
      Build: {import.meta.env.DEV ? "Development" : "Production"} (Static)
    </span>
  </div>
</div>

{#if !data.dariApi}
  <div class="offline-banner" role="status">
    <p>
      <strong>Fallback Offline:</strong> Server API tidak dapat dihubungi, sehingga katalog
      menampilkan data cadangan lokal.
    </p>
    <button type="button" class="btn-retry" onclick={() => invalidateAll()}>
      Coba Hubungkan Ulang
    </button>
  </div>
{/if}

<div class="filter-bar">
  <input
    type="text"
    bind:value={kataKunci}
    placeholder="Cari nama menu..."
  />
  <select bind:value={kategoriDipilih}>
    <option value="Semua">Semua Kategori</option>
    <option value="Kopi">Kopi</option>
    <option value="Non-Kopi">Non-Kopi</option>
    <option value="Makanan">Makanan</option>
  </select>
</div>

<p class="meta">Menampilkan <strong>{menuTersaring.length}</strong> menu</p>

{#if menuTersaring.length === 0}
  <div class="empty-state">
    <p>Tidak ada menu yang cocok dengan pencarianmu.</p>
  </div>
{:else}
  <div class="grid-menu">
    {#each menuTersaring as menu (menu.id)}
      <MenuCard {menu} />
    {/each}
  </div>
{/if}

<style>
  .page-head {
    display: flex;
    align-items: flex-end;
    justify-content: space-between;
    gap: 1rem;
    flex-wrap: wrap;
    margin-bottom: 1.5rem;
  }

  h1 {
    font-size: clamp(1.75rem, 3vw, 2.35rem);
    margin-bottom: 0.35rem;
  }

  .subtitle {
    margin: 0;
    color: var(--text-muted);
    font-size: 0.96rem;
  }

  .status-group {
    display: flex;
    align-items: center;
    gap: 0.5rem;
    flex-wrap: wrap;
  }

  .build-pill {
    display: inline-flex;
    align-items: center;
    font-size: 0.8rem;
    font-weight: 600;
    padding: 0.42rem 0.9rem;
    border-radius: 999px;
    color: var(--text-muted);
    background: var(--surface-solid);
    border: 1px solid var(--border);
  }

  .status-pill {
    display: inline-flex;
    align-items: center;
    gap: 0.45rem;
    font-size: 0.8rem;
    font-weight: 700;
    padding: 0.42rem 0.9rem;
    border-radius: 999px;
    border: 1px solid transparent;
  }

  .status-dot {
    width: 8px;
    height: 8px;
    border-radius: 50%;
    background: currentColor;
  }

  .status-pill.online {
    color: var(--sage);
    background: var(--sage-bg);
    border-color: var(--sage-border);
  }

  .status-pill.offline {
    color: var(--amber);
    background: var(--amber-bg);
    border-color: var(--amber-border);
  }

  .offline-banner {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 1rem;
    flex-wrap: wrap;
    padding: 0.85rem 1.1rem;
    margin-bottom: 1.1rem;
    border-radius: var(--radius-md);
    background: var(--amber-bg);
    border: 1px solid var(--amber-border);
    color: var(--amber);
    font-size: 0.9rem;
  }

  .offline-banner p {
    margin: 0;
  }

  .btn-retry {
    font-size: 0.82rem;
    font-weight: 600;
    padding: 0.42rem 0.9rem;
    border-radius: 999px;
    border: 1px solid var(--amber-border);
    background: var(--surface-solid);
    color: var(--amber);
    cursor: pointer;
  }

  .btn-retry:hover {
    filter: brightness(0.97);
  }

  .filter-bar {
    display: grid;
    grid-template-columns: 1fr 220px;
    gap: 0.85rem;
    padding: 0.85rem;
    border-radius: var(--radius-md);
    background: var(--surface);
    border: 1px solid var(--border);
    box-shadow: var(--shadow-sm);
    margin-bottom: 1rem;
  }

  .meta {
    margin: 0 0 1.2rem;
    font-size: 0.88rem;
    color: var(--text-muted);
  }

  .meta strong {
    color: var(--espresso);
  }

  .grid-menu {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(260px, 1fr));
    gap: 1.1rem;
  }

  .empty-state {
    text-align: center;
    padding: 3rem 1.5rem;
    border-radius: var(--radius-md);
    background: var(--surface-solid);
    border: 1px dashed var(--border-strong);
    color: var(--text-muted);
  }

  @media (max-width: 640px) {
    .filter-bar {
      grid-template-columns: 1fr;
    }
  }
</style>
