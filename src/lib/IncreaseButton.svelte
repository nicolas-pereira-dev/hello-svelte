<script>
    let {a=$bindable(), b=$bindable()} = $props();
</script>

<div>
    <button onclick={()=>a++}>Add 1 to {a}</button>
    <button onclick={()=>b++}>Add 1 to {b}</button>
</div>