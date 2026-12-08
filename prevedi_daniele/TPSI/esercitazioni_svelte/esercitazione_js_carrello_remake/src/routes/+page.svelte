<script>
    import { arrayCarrello, risultatoVisibile } from '../lib/store.js'
    import Button from '#lib/components/button.svelte'
    import Input from '#lib/components/input.svelte'
    import Result from '#lib/components/result.svelte'

    let prodottoTemp = {
        prodotto: "",
        quantita: 1,
        costo: 1
    }

    function aggiungiAlCarrello(prodotto){
        $arrayCarrello = [...$arrayCarrello, {...prodotto}]
    }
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
            <td><Input posizione="inserimento" bind:value={prodottoTemp.prodotto} id="prodotto" type="text" size=30 /></td>
            <td><Input posizione="inserimento" bind:value={prodottoTemp.quantita} id="quantita" type="number" min=1 /></td>
            <td><Input posizione="inserimento" bind:value={prodottoTemp.costo} id="costo" type="number" min=1 /></td>
            <td><Button nomeIcona="add" on:click={() => aggiungiAlCarrello(prodottoTemp)}/></td>
            <td><Button nomeIcona="functions" on:click={() => $risultatoVisibile = !$risultatoVisibile}/></td>
        </tr>
        {#each $arrayCarrello as prodotto, indiceProdotto}
            <tr>
                <td>{prodotto.prodotto}</td>
                <td><Input posizione="modifica" bind:value={$arrayCarrello[indiceProdotto].quantita} id="quantita" type="number" min=1 /></td>
                <td>{prodotto.costo}</td>
                <td>{(prodotto.quantita * prodotto.costo).toFixed(2) + " €"}</td>
                <td><Button nomeIcona="delete" on:click={() => $arrayCarrello = $arrayCarrello.filter((_, i) => i !== indiceProdotto)} /></td>
            </tr>
        {/each}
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