<script>
    import { arrayCarrello } from '../lib/store.js'

    let totale
    $: totale = $arrayCarrello.reduce((acc, item) => acc + (item.prezzo * item.quantita), 0)
</script>

<table>
    <tbody>
        <tr>
            <td colspan=4>
                <hr>
            </td>
        </tr>
        <tr>
            <td colspan=3>
                TOTALE
            </td>
            <td class="importo">{totale} €</td>
        </tr>
        <tr>
            <td colspan=4>
                <hr>
            </td>
        </tr>
    </tbody>
</table>

<style>
    .importo {
        font-weight: bolder;
    }
</style>