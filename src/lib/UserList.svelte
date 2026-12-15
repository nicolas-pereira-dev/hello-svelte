<script>
    import axios from "axios";
    import { onDestroy, onMount } from "svelte";

    let users = [];
    let selectedUsers = [];
    let nbrOfUser = 5;
    let url = `https://randomuser.me/api/?results=${nbrOfUser}`;
    let data = axios.get(url).then((response) => {
        let result = response.data.results;
        console.log(result);
        users = result;
        return result;
    });

    // onMount(() => {
    //     axios
    //         .get(url)
    //         .then((response) => {
    //             let result = response.data.results;
    //             console.log(result);
    //             users = result;
    //         });
    // });

    onDestroy(() => {
        // Close connections and stuff.
    });
</script>

{#await data}
    <p>Fetching users from API...</p>
{:then}
    <section>
        {#each users as user}
            <div>
                <span><strong>Gender:</strong> {user.gender}</span>
                <span><strong>Title:</strong> {user.name.title}</span>
                <span><strong>Firstname:</strong> {user.name.first}</span>
                <span><strong>Lastname:</strong> {user.name.last}</span>
                <input type="checkbox" bind:group={selectedUsers} value={user.id.value}/>
            </div>
        {/each}
        <h3>Selected ids: </h3>
        {selectedUsers}
    </section>
{/await}
