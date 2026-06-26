<script>
  import { onMount } from 'svelte';

  const API_URL = import.meta.env.VITE_API_URL ?? 'http://localhost:8080';

  let greeting = '';
  let loading = true;
  let error = null;

  async function fetchGreeting() {
    loading = true;
    error = null;
    try {
      const res = await fetch(`${API_URL}/greeting`);
      if (!res.ok) throw new Error(`HTTP ${res.status}`);
      const data = await res.json();
      greeting = data.greeting;
    } catch (e) {
      error = e.message;
    } finally {
      loading = false;
    }
  }

  onMount(fetchGreeting);
</script>

<main>
  <div class="center">
    <div class="wave" role="img" aria-label="waving hand">👋</div>

    {#if loading}
      <p class="message loading">Loading…</p>
    {:else if error}
      <p class="message error">Could not reach the server: {error}</p>
    {:else}
      <p class="message">{greeting}</p>
    {/if}

    <button on:click={fetchGreeting} disabled={loading}>New greeting</button>
  </div>
</main>

<style>
  :global(*, *::before, *::after) {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
  }

  :global(body) {
    min-height: 100vh;
    background: linear-gradient(135deg, #0f0c29, #302b63, #24243e);
    font-family: 'Segoe UI', system-ui, sans-serif;
    color: #fff;
  }

  main {
    min-height: 100vh;
    display: flex;
    align-items: center;
    justify-content: center;
  }

  .center {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 1.5rem;
    text-align: center;
    padding: 2rem;
  }

  .wave {
    font-size: 5rem;
    animation: wave 1.8s ease-in-out infinite;
    transform-origin: 70% 70%;
    user-select: none;
    filter: drop-shadow(0 0 18px rgba(255, 220, 100, 0.6));
  }

  @keyframes wave {
    0%   { transform: rotate(0deg); }
    15%  { transform: rotate(18deg); }
    30%  { transform: rotate(-10deg); }
    45%  { transform: rotate(18deg); }
    60%  { transform: rotate(-6deg); }
    75%  { transform: rotate(10deg); }
    100% { transform: rotate(0deg); }
  }

  .message {
    font-size: clamp(1.6rem, 4vw, 2.8rem);
    font-weight: 700;
    letter-spacing: 0.01em;
    background: linear-gradient(90deg, #f9d423, #ff4e50);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
    text-shadow: none;
    max-width: 36ch;
  }

  .message.loading {
    background: none;
    -webkit-text-fill-color: rgba(255, 255, 255, 0.45);
    font-size: 1.2rem;
    font-weight: 400;
    letter-spacing: 0.08em;
    text-transform: uppercase;
  }

  .message.error {
    background: none;
    -webkit-text-fill-color: #ff6b6b;
    font-size: 1rem;
    font-weight: 400;
  }

  button {
    margin-top: 0.5rem;
    padding: 0.65rem 2rem;
    border: none;
    border-radius: 2rem;
    background: linear-gradient(90deg, #f9d423, #ff4e50);
    color: #1a1a2e;
    font-size: 0.95rem;
    font-weight: 700;
    cursor: pointer;
    transition: opacity 0.2s, transform 0.15s;
    letter-spacing: 0.04em;
  }

  button:hover:not(:disabled) {
    opacity: 0.88;
    transform: translateY(-2px);
  }

  button:disabled {
    opacity: 0.4;
    cursor: not-allowed;
  }
</style>
