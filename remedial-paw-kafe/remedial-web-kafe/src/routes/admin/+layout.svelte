<script lang="ts">
  import type { Snippet } from "svelte";
  import { goto } from "$app/navigation";
  import { sesi, logout } from "#lib/auth.svelte.ts";

  let { children }: { children: Snippet } = $props();

  $effect(() => {
    if (!sesi.token) {
      const timer = setTimeout(() => {
        goto("/login", { replaceState: true });
      }, 800);
      return () => clearTimeout(timer);
    }
  });
</script>

{#if sesi.token}
  <div class="admin-bar">
    <div class="admin-info">
      <span class="admin-title">Dashboard Admin</span>
      <span class="user-pill">{sesi.user?.email ?? "Admin"}</span>
    </div>
    <button class="btn-logout" onclick={logout}>Keluar</button>
  </div>

  {@render children()}
{:else}
  <p class="redirect-msg">Mengalihkan ke halaman login...</p>
{/if}

<style>
  .admin-bar {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 1rem;
    flex-wrap: wrap;
    padding: 0.9rem 1.25rem;
    margin-bottom: 1.5rem;
    border-radius: var(--radius-md);
    background: var(--surface-solid);
    border: 1px solid var(--border);
    box-shadow: var(--shadow-sm);
  }

  .admin-info {
    display: flex;
    align-items: center;
    gap: 0.75rem;
    flex-wrap: wrap;
  }

  .admin-title {
    font-family: "Fraunces", Georgia, serif;
    font-weight: 700;
    font-size: 1.05rem;
    color: var(--espresso);
  }

  .user-pill {
    font-size: 0.8rem;
    font-weight: 600;
    color: var(--caramel);
    background: var(--caramel-soft);
    padding: 0.28rem 0.75rem;
    border-radius: 999px;
  }

  .btn-logout {
    font-size: 0.85rem;
    font-weight: 600;
    padding: 0.48rem 1rem;
    border-radius: 999px;
    border: 1px solid var(--border-strong);
    background: transparent;
    color: var(--text-muted);
    cursor: pointer;
    transition: background-color 0.15s ease, color 0.15s ease, border-color 0.15s ease;
  }

  .btn-logout:hover {
    background: var(--rose-bg);
    border-color: var(--rose-border);
    color: var(--rose);
  }

  .redirect-msg {
    text-align: center;
    padding: 3rem 1rem;
    color: var(--text-muted);
    font-weight: 500;
  }
</style>
