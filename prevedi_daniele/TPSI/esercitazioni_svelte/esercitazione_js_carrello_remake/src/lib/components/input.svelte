<script>
    export let posizione = "inserimento"
    export let id
    export let type
    export let size = type !== "text" ? undefined : 30
    export let min = type !== "number" ? undefined : 1
    export let value
</script>

<input {id} {type} {size} {min} bind:value />