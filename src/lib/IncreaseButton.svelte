<script>
    import { handlers } from "svelte/legacy";

    let {a=$bindable(), b=$bindable()} = $props();

    function hey () {
        console.log('Hey!');
    }

    function once(callback) {
        let flag = false;
        return () => {
            if(!flag){
                flag = true;
                callback();
            }
        }
    }
</script>

<div>
    <button onclick={()=>a++}>Add 1 to {a}</button>
    <button onclick={()=>b++}>Add 1 to {b}</button>

    <button onclick={once(hey)}>Ok</button>
</div>