<script>
  import './app.css';
  import Table from './lib/Table.svelte';
  let src = 'https://upload.wikimedia.org/wikipedia/commons/1/1b/Svelte_Logo.svg?utm_source=fr.wikipedia.org&utm_campaign=index&utm_content=original';
  let name = 'world';
  
  let input = $state('hello');
  let click = () => {
    input = Array.from(input).reverse().join('');
  }

  let a = $state(10);
  let b = $state(10);

  $effect(() => {
    console.log("Chagement sur les états.");
    console.log(input, a, b);
  })
</script>

<section class="main-section">
  <h1>Hello <span>{name}</span>!</h1>
  <img {src} width="100" alt="logo">
  <div>
    <input bind:value={input} />
    <button onclick={click}>Reverse me</button>
    <div>
      <button onclick={()=>a++}>Add 1 to {a}</button>
      <button onclick={()=>b++}>Add 1 to {b}</button>
    </div>
  </div>
  <Table {input} {a} {b}/>
</section>