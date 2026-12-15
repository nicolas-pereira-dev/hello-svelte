<script>
  import './app.css';
  import Table from './lib/Table.svelte';
  import IncreaseButton from './lib/IncreaseButton.svelte';
  import Greetings from './lib/Greetings.svelte';
  import UserList from './lib/UserList.svelte';

  let logo;
  let src = 'https://upload.wikimedia.org/wikipedia/commons/1/1b/Svelte_Logo.svg?utm_source=fr.wikipedia.org&utm_campaign=index&utm_content=original';
  let name = 'world';
  
  let input = $state('hello');
  let deg = 0;
  let click = () => {
    deg = (deg + 90) % 180;
    input = Array.from(input).reverse().join('');
    logo.style = `transform: rotate(${deg}deg);`;
  }

  let a = $state(10);
  let b = $state(10);

  $effect(() => {
    console.log("Chagement sur les états.");
    console.log(input, a, b);
  });
</script>

<section class="main-section">
  <h1>Hello <span>{name}</span>!</h1>
  <img {src} width="50" alt="logo" bind:this={logo}>
  <div>
    <input bind:value={input} />
    <button onclick={click}>Reverse me</button>
    <IncreaseButton bind:a={a} bind:b={b}/>
  </div>
  <Table {input} {a} {b}/>
  <hr>
  <Greetings display={true} />
  <hr>
  <UserList />
</section>
