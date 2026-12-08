<script>
    export let typeInput = "";
    export let idInput = "";
    export let value = "";
    export let sizeInput = 15;
    export let minInput;
    export let datalistOptions = [];
</script>

<input
    type={typeInput === "datalist" ? "text" : typeInput}
    id={idInput}
    list={typeInput === "datalist" ? idInput : undefined}
    bind:value
    size={typeInput === "text" ? sizeInput : undefined}
    min={typeInput === "number" || typeInput === "month" ? minInput : undefined}
/>

{#if typeInput === "datalist"}
    <datalist id={idInput}>
        {#each datalistOptions as option}
            <option value={option}></option>
        {/each}
    </datalist>
{/if}