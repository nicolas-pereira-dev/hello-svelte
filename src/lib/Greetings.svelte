<script>
    import UserCard from "./UserCard.svelte";

    let globalIndex = 0;
    let {display = $bindable()} = $props();
    let userList = $state([]);
    let user = $state({
        id: -1,
        firstname: 'John',
        lastname: '<strong>Doe</strong>'
    });

    function addUser() {
        userList.push({...user, id: globalIndex++})
    }

    function deleteUser(id) {
        userList = userList.filter(u => u.id != id);
    }

   
    $inspect(user, display);
</script>

<section>
    <h3>Welcome there!</h3>
    <form>
        <label for="hide-card">Hide user card: </label>
        <input type="checkbox" name="hide-card" bind:checked={display}>
        <label for="firstname">Firstname: </label>
        <input name="firstname" bind:value={user.firstname}/>
        <label for="lastname">Lastname:</label>
        <input name="lastname" bind:value={user.lastname} />

    </form>
    <!-- <div style={ display ? '' : 'display:none;'}> -->
     {#if display}
        <div>
            <button onclick={addUser}>Add user</button>
            {#each userList as u}
                <UserCard {...u} {deleteUser} />
                {:else}
                <p>No user posted yet.</p>
            {/each}
        </div>
    {/if}
</section> 