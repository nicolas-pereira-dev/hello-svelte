<script>
    let {input, a, b} = $props();
    let sum = $derived(a+b);
</script>

<h3>Reversed:</h3>
<p>{input}</p>
<p>The sum of a plus b equals {sum}</p>