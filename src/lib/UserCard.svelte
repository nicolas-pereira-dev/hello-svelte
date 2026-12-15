<script>
    let {firstname, lastname, id, deleteUser} = $props();
</script>

<section>
    <div>
        <span>{@html firstname}</span>
        <span>{@html lastname}</span>
        <span>({id})</span>
        <button onclick={() => deleteUser(id)}>x</button>
    </div>
</section>
