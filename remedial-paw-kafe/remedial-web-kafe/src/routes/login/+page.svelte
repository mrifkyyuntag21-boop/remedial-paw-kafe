<script lang="ts">
  import { goto } from "$app/navigation";
  import { sesi, simpanSesi } from "#lib/auth.svelte.ts";

  const API_URL = import.meta.env.VITE_API_URL || "http://localhost:4000/api";

  let email = $state("");
  let password = $state("");
  let pesan = $state("");
  let mengirim = $state(false);

  $effect(() => {
    if (sesi.token) {
      goto("/admin/menu", { replaceState: true });
    }
  });

  async function kirim(event: SubmitEvent) {
    event.preventDefault();
    pesan = "";
    mengirim = true;

    try {
      const respons = await fetch(`${API_URL}/auth/login`, {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({ email, password }),
      });

      const isi = await respons.json();
      if (!respons.ok || !isi.success) {
        pesan = isi.message ?? "Login gagal.";
        return;
      }

      simpanSesi(isi.data.token, { email });
      goto("/admin/menu");
    } catch {
      pesan = "Tidak dapat terhubung ke server API.";
    } finally {
      mengirim = false;
    }
  }
</script>

<div class="auth-wrap">
  <div class="auth-card">
    <div class="auth-accent"></div>
    <div class="auth-head">
      <span class="auth-tag">Portal Pengelola</span>
      <h1>Masuk Admin</h1>
      <p>Gunakan akun kasir atau pengelola untuk mengatur menu &amp; stok.</p>
    </div>

    <form onsubmit={kirim} class="form-login">
      <label>
        Email
        <input type="email" bind:value={email} placeholder="admin@kafe.com" required />
      </label>

      <label>
        Password
        <input type="password" bind:value={password} placeholder="••••••••" required />
      </label>

      <button type="submit" class="btn-submit" disabled={mengirim}>
        {mengirim ? "Memproses..." : "Masuk ke Dashboard"}
      </button>
    </form>

    {#if pesan}
      <p class="galat">{pesan}</p>
    {/if}
  </div>
</div>

<style>
  .auth-wrap {
    min-height: calc(100vh - 180px);
    display: grid;
    place-items: center;
    padding: 1.5rem 0;
  }

  .auth-card {
    position: relative;
    width: 100%;
    max-width: 420px;
    padding: 2.2rem 2rem;
    border-radius: var(--radius-lg);
    background: var(--surface-solid);
    border: 1px solid var(--border);
    box-shadow: var(--shadow-lg);
    overflow: hidden;
  }

  .auth-accent {
    position: absolute;
    inset: 0 0 auto 0;
    height: 4px;
    background: linear-gradient(90deg, var(--espresso), var(--caramel), var(--sage));
  }

  .auth-head {
    margin-bottom: 1.6rem;
  }

  .auth-tag {
    display: inline-block;
    font-size: 0.72rem;
    font-weight: 700;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    color: var(--caramel);
    margin-bottom: 0.5rem;
  }

  h1 {
    font-size: 1.85rem;
    margin-bottom: 0.4rem;
  }

  .auth-head p {
    margin: 0;
    font-size: 0.9rem;
    line-height: 1.55;
    color: var(--text-muted);
  }

  .form-login {
    display: flex;
    flex-direction: column;
    gap: 1.1rem;
  }

  .btn-submit {
    width: 100%;
    margin-top: 0.35rem;
  }

  .galat {
    margin: 1rem 0 0;
    padding: 0.75rem 0.95rem;
    border-radius: var(--radius-sm);
    background: var(--rose-bg);
    border: 1px solid var(--rose-border);
    color: var(--rose);
    font-size: 0.88rem;
    font-weight: 600;
  }
</style>
