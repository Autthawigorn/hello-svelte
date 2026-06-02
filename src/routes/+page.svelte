<script lang="ts">
  let count = $state(0)
  function increment() {
    count += 1;
  }
</script>

<h1>Counter: {count}</h1>
<button onclick={increment}>Increment</button>

<style>
  h1 {
    color: #ff3e00;
    font-size: 2.5rem;
    font-weight: 700;
  }

  button {
    background-color: #ff3e00;
    color: white;
    padding: 0.5rem 1rem;
    border: none;
    border-radius: 0.25rem;
    cursor: pointer;
    font-size: 1rem;
    transition: background-color 0.2s;
  }

  button:hover {
    background-color: #cc3200;
  }
</style>
