<script lang="ts">
  import "../app.css";
  import type { Snippet } from "svelte";
  import { sesi } from "#lib/auth.svelte.ts";

  let { children }: { children: Snippet } = $props();
</script>

<header class="navbar">
  <div class="nav-inner">
    <a href="/" class="brand">
      <span class="dot"></span>
      <span class="brand-text">Kafe Kampus</span>
    </a>

    <nav class="nav-links">
      <a href="/">Beranda</a>
      <a href="/menu">Katalog Menu</a>
      <a href="/admin/menu">Admin</a>
      {#if !sesi.token}
        <a href="/login" class="nav-cta">Masuk</a>
      {/if}
    </nav>
  </div>
</header>

<main class="container">
  {@render children()}
</main>

<footer class="site-footer">
  <div class="footer-inner">
    <span>Kafe Kampus</span>
    <span>
      Build: SvelteKit Static ({import.meta.env.DEV ? "Development" : "Production"})
    </span>
  </div>
</footer>

<style>
  .navbar {
    position: sticky;
    top: 0;
    z-index: 20;
    backdrop-filter: blur(14px);
    -webkit-backdrop-filter: blur(14px);
    background: rgba(250, 246, 240, 0.82);
    border-bottom: 1px solid var(--border);
  }

  .nav-inner {
    max-width: 1120px;
    margin: 0 auto;
    padding: 0.9rem 1.25rem;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 1rem;
  }

  .brand {
    display: inline-flex;
    align-items: center;
    gap: 0.6rem;
    font-family: "Fraunces", Georgia, serif;
    font-weight: 700;
    font-size: 1.18rem;
    color: var(--espresso);
  }

  .dot {
    width: 11px;
    height: 11px;
    border-radius: 50%;
    background: linear-gradient(135deg, var(--caramel) 0%, #e08d5e 100%);
    box-shadow: 0 0 0 4px rgba(185, 98, 56, 0.16);
  }

  .nav-links {
    display: flex;
    align-items: center;
    gap: 0.4rem;
    flex-wrap: wrap;
  }

  .nav-links a:not(.nav-cta) {
    font-size: 0.9rem;
    font-weight: 600;
    color: var(--text-muted);
    padding: 0.48rem 0.9rem;
    border-radius: 999px;
    transition: background-color 0.16s ease, color 0.16s ease;
  }

  .nav-links a:not(.nav-cta):hover {
    color: var(--espresso);
    background: rgba(185, 98, 56, 0.1);
  }

  .nav-cta {
    margin-left: 0.35rem;
    font-size: 0.88rem;
    font-weight: 600;
    padding: 0.5rem 1.1rem;
    border-radius: 999px;
    background: var(--espresso);
    color: #fffaf4;
    box-shadow: 0 4px 12px rgba(44, 29, 23, 0.18);
    transition: transform 0.15s ease, background-color 0.15s ease;
  }

  .nav-cta:hover {
    transform: translateY(-1px);
    background: var(--caramel);
  }

  .site-footer {
    margin-top: 3rem;
    border-top: 1px solid var(--border);
    color: var(--text-muted);
    font-size: 0.82rem;
  }

  .footer-inner {
    max-width: 1120px;
    margin: 0 auto;
    padding: 1rem 1.25rem;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 0.75rem;
    flex-wrap: wrap;
  }
</style>
