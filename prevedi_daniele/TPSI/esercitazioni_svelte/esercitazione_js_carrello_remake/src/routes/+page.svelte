<script>
    import { arrayCarrello, risultatoVisibile } from '../lib/store.js'
    import Button from '#lib/components/button.svelte'
    import Input from '#lib/components/input.svelte'
    import Result from '#lib/components/result.svelte'
</script>

<table id="carrello">
    <thead>
        <tr>
            <th>Prodotto</th>
            <th>Quantità</th>
            <th>Costo</th>
            <th></th>
            <th></th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><Input posizione="inserimento" id="prodotto" type="text" size=30 /></td>
            <td><Input posizione="inserimento" id="quantita" type="number" min=1 /></td>
            <td><Input posizione="inserimento" id="costo" type="number" min=1 /></td>
            <td><Button nomeIcona="add" on:click={}</td>
            <td><Button nomeIcona="functions" on:click={}</td>
        </tr>
    </tbody>
</table>
{#if $risultatoVisibile}
    <Result />
{/if}

<style>
    table {
        margin: auto;
        width: 40%;
        border-spacing: 0px 15px;
        text-align: center;
    }
    
    th {
        font-size: 20px;
    }

    .importo {
        font-weight: bolder;
    }
</style>