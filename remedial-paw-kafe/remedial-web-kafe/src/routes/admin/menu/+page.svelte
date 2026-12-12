<script lang="ts">
  import { onMount } from "svelte";
  import {
    listMenu,
    createMenu,
    updateMenu,
    deleteMenu,
    ApiError,
    type Menu,
    type KategoriMenu,
  } from "#lib/api.ts";

  let daftarMenu = $state<Menu[]>([]);
  let memuat = $state(true);
  let mengirim = $state(false);
  let pesan = $state("");
  let galatField = $state<{ field: string; message: string }[]>([]);

  let editId = $state<number | null>(null);
  let nama = $state("");
  let kategori = $state<KategoriMenu>("Kopi");
  let harga = $state(15000);
  let stok = $state(10);

  async function muat() {
    memuat = true;
    try {
      daftarMenu = await listMenu();
    } catch (e) {
      pesan = e instanceof ApiError ? e.message : "Gagal memuat daftar menu.";
    } finally {
      memuat = false;
    }
  }

  onMount(muat);

  function resetForm() {
    editId = null;
    nama = "";
    kategori = "Kopi";
    harga = 15000;
    stok = 10;
    galatField = [];
  }

  function mulaiEdit(item: Menu) {
    editId = item.id;
    nama = item.nama;
    kategori = item.kategori;
    harga = item.harga;
    stok = item.stok;
    pesan = "";
    galatField = [];
  }

  async function simpan(event: SubmitEvent) {
    event.preventDefault();
    mengirim = true;
    pesan = "";
    galatField = [];

    const payload = {
      nama,
      kategori,
      harga: Number(harga),
      stok: Number(stok),
    };

    try {
      if (editId !== null) {
        await updateMenu(editId, payload);
        pesan = "Menu berhasil diperbarui.";
      } else {
        await createMenu(payload);
        pesan = "Menu baru berhasil ditambahkan.";
      }
      resetForm();
      await muat();
    } catch (e) {
      if (e instanceof ApiError) {
        pesan = e.message;
        galatField = e.errors;
      } else {
        pesan = "Terjadi kesalahan tak terduga.";
      }
    } finally {
      mengirim = false;
    }
  }

  async function hapus(id: number) {
    if (!confirm("Yakin ingin menghapus menu ini?")) return;
    pesan = "";
    try {
      await deleteMenu(id);
      if (editId === id) resetForm();
      pesan = "Menu berhasil dihapus.";
      await muat();
    } catch (e) {
      pesan = e instanceof ApiError ? e.message : "Gagal menghapus menu.";
    }
  }
</script>

<div class="admin-grid">
  <section class="panel form-panel">
    <h2>{editId !== null ? `Edit Menu #${editId}` : "Tambah Menu"}</h2>

    <form onsubmit={simpan} novalidate class="form-menu">
      <label>
        Nama Menu
        <input type="text" bind:value={nama} placeholder="Contoh: Es Kopi Susu" />
      </label>

      <label>
        Kategori
        <select bind:value={kategori}>
          <option value="Kopi">Kopi</option>
          <option value="Non-Kopi">Non-Kopi</option>
          <option value="Makanan">Makanan</option>
        </select>
      </label>

      <div class="row-2">
        <label>
          Harga (Rp)
          <input type="number" bind:value={harga} />
        </label>

        <label>
          Stok
          <input type="number" bind:value={stok} />
        </label>
      </div>

      <div class="aksi-form">
        <button type="submit" class="btn-primary" disabled={mengirim}>
          {#if mengirim}
            Menyimpan...
          {:else if editId !== null}
            Simpan Perubahan
          {:else}
            Tambah Menu
          {/if}
        </button>

        {#if editId !== null}
          <button type="button" class="btn-ghost" onclick={resetForm}>Batal</button>
        {/if}
      </div>
    </form>

    {#if pesan}
      <p class="pesan" class:is-error={galatField.length > 0}>{pesan}</p>
    {/if}

    {#if galatField.length > 0}
      <ul class="galat">
        {#each galatField as g (g.field + g.message)}
          <li><strong>{g.field}</strong>: {g.message}</li>
        {/each}
      </ul>
    {/if}
  </section>

  <section class="panel table-panel">
    <div class="panel-head">
      <h2>Daftar Menu</h2>
      <span class="count">{daftarMenu.length} item</span>
    </div>

    {#if memuat}
      <p class="muted">Memuat data menu...</p>
    {:else if daftarMenu.length === 0}
      <p class="muted">Belum ada menu di database.</p>
    {:else}
      <div class="table-wrap">
        <table class="tabel-menu">
          <thead>
            <tr>
              <th>Menu</th>
              <th>Harga</th>
              <th>Stok</th>
              <th class="right">Aksi</th>
            </tr>
          </thead>
          <tbody>
            {#each daftarMenu as item (item.id)}
              <tr class:editing={editId === item.id}>
                <td>
                  <div class="item-name">{item.nama}</div>
                  <div class="item-cat">{item.kategori}</div>
                </td>
                <td class="nowrap">Rp {item.harga.toLocaleString("id-ID")}</td>
                <td>
                  <span class="stok-tag" class:habis={item.stok === 0}>
                    {item.stok}
                  </span>
                </td>
                <td class="aksi-kolom">
                  <button class="btn-sm" onclick={() => mulaiEdit(item)}>Edit</button>
                  <button class="btn-sm danger" onclick={() => hapus(item.id)}>Hapus</button>
                </td>
              </tr>
            {/each}
          </tbody>
        </table>
      </div>
    {/if}
  </section>
</div>

<style>
  .admin-grid {
    display: grid;
    grid-template-columns: 360px 1fr;
    gap: 1.5rem;
    align-items: start;
  }

  .panel {
    padding: 1.5rem;
    border-radius: var(--radius-md);
    background: var(--surface-solid);
    border: 1px solid var(--border);
    box-shadow: var(--shadow-sm);
  }

  .form-panel {
    position: sticky;
    top: 5.5rem;
  }

  h2 {
    font-size: 1.35rem;
    margin-bottom: 1.15rem;
  }

  .form-menu {
    display: flex;
    flex-direction: column;
    gap: 0.95rem;
  }

  .row-2 {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 0.75rem;
  }

  .aksi-form {
    display: flex;
    gap: 0.65rem;
    margin-top: 0.35rem;
  }

  .aksi-form .btn-primary {
    flex: 1;
  }

  .pesan {
    margin: 1rem 0 0;
    padding: 0.72rem 0.9rem;
    border-radius: var(--radius-sm);
    font-size: 0.86rem;
    font-weight: 600;
    background: var(--sage-bg);
    border: 1px solid var(--sage-border);
    color: var(--sage);
  }

  .pesan.is-error {
    background: var(--rose-bg);
    border-color: var(--rose-border);
    color: var(--rose);
  }

  .galat {
    margin: 0.65rem 0 0;
    padding: 0.75rem 1rem 0.75rem 1.8rem;
    border-radius: var(--radius-sm);
    background: var(--rose-bg);
    border: 1px solid var(--rose-border);
    color: var(--rose);
    font-size: 0.83rem;
    line-height: 1.5;
  }

  .panel-head {
    display: flex;
    align-items: center;
    justify-content: space-between;
    margin-bottom: 1rem;
  }

  .panel-head h2 {
    margin: 0;
  }

  .count {
    font-size: 0.78rem;
    font-weight: 700;
    padding: 0.28rem 0.72rem;
    border-radius: 999px;
    background: var(--bg-soft);
    color: var(--espresso);
  }

  .muted {
    color: var(--text-muted);
    font-size: 0.92rem;
    margin: 0.5rem 0;
  }

  .table-wrap {
    overflow-x: auto;
  }

  .tabel-menu {
    width: 100%;
    border-collapse: collapse;
    font-size: 0.92rem;
  }

  .tabel-menu th {
    text-align: left;
    font-size: 0.74rem;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.08em;
    color: var(--text-muted);
    padding: 0.65rem 0.75rem;
    border-bottom: 1px solid var(--border-strong);
  }

  .tabel-menu th.right {
    text-align: right;
  }

  .tabel-menu td {
    padding: 0.85rem 0.75rem;
    border-bottom: 1px solid var(--border);
    vertical-align: middle;
  }

  .tabel-menu tr:last-child td {
    border-bottom: none;
  }

  .tabel-menu tr.editing {
    background: var(--caramel-soft);
  }

  .item-name {
    font-weight: 700;
    color: var(--espresso);
  }

  .item-cat {
    font-size: 0.78rem;
    color: var(--text-muted);
    margin-top: 0.15rem;
  }

  .nowrap {
    white-space: nowrap;
    font-weight: 600;
  }

  .stok-tag {
    display: inline-block;
    min-width: 2.1rem;
    text-align: center;
    font-size: 0.8rem;
    font-weight: 700;
    padding: 0.22rem 0.55rem;
    border-radius: 999px;
    background: var(--sage-bg);
    color: var(--sage);
    border: 1px solid var(--sage-border);
  }

  .stok-tag.habis {
    background: var(--rose-bg);
    color: var(--rose);
    border-color: var(--rose-border);
  }

  .aksi-kolom {
    text-align: right;
    white-space: nowrap;
  }

  .btn-sm {
    font-size: 0.8rem;
    font-weight: 600;
    padding: 0.38rem 0.75rem;
    border-radius: 8px;
    border: 1px solid var(--border-strong);
    background: var(--surface-solid);
    color: var(--espresso);
    cursor: pointer;
    margin-left: 0.35rem;
    transition: background-color 0.15s ease, border-color 0.15s ease, color 0.15s ease;
  }

  .btn-sm:hover {
    background: var(--bg-soft);
    border-color: var(--caramel);
  }

  .btn-sm.danger:hover {
    background: var(--rose-bg);
    border-color: var(--rose-border);
    color: var(--rose);
  }

  @media (max-width: 860px) {
    .admin-grid {
      grid-template-columns: 1fr;
    }

    .form-panel {
      position: static;
    }
  }
</style>
