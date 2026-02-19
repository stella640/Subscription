<script>
  import { createEventDispatcher } from 'svelte';
  const dispatch = createEventDispatcher();

  function handleClick() {
    dispatch('proceed');
  }
</script>

<div class="wrapper">
  <div class="card">
    <h2>Your subscription has expired</h2>
    <p>Please renew your subscription to continue using our services.</p>
    <button on:click={handleClick}>
      Continue
    </button>
  </div>
</div>

<style>
  .wrapper {
    min-height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
    background: linear-gradient(135deg, #eef2ff, #f8fafc);
  }

  .card {
    background: white;
    padding: 2.5rem;
    border-radius: 12px;
    box-shadow: 0 10px 25px rgba(0, 0, 0, 0.08);
    text-align: center;
    max-width: 400px;
    width: 90%;
  }

  h2 {
    margin-bottom: 0.75rem;
    font-size: 1.4rem;
    color: #1e293b;
  }

  p {
    margin-bottom: 1.75rem;
    color: #64748b;
    font-size: 0.95rem;
  }

  button {
    width: 100%;
    padding: 0.75rem;
    border-radius: 8px;
    border: none;
    background-color: #4f46e5;
    color: white;
    font-weight: 600;
    cursor: pointer;
    transition: all 0.2s ease;
  }

  button:hover {
    background-color: #4338ca;
  }

  button:active {
    transform: scale(0.98);
  }
</style>
