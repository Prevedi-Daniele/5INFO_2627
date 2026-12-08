<svelte:head>
    <link rel="stylesheet" href="https://fonts.googleapis.com/icon?family=Material+Icons">
</svelte:head>

<script>
    import {createEventDispatcher} from 'svelte'

    const dispatch = createEventDispatcher()

    export let nomeIcona

    function handleClick() {
        dispatch('click')
    }
</script>

<span class="material-icons icon" on:click={handleClick}>{nomeIcona}</span>

<style>
    .icon {
        color: black;
        font-size: 2rem;
    }

    .icon:hover {
        cursor: pointer;
        color: green;
        font-weight: bolder;
    }

    .icon-remove {
        color: red;
    }


    .icon-remove:hover {
        font-weight: bolder;
    }
</style>