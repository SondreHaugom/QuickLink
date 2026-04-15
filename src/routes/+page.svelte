<script>
import { onMount } from 'svelte';
import { on } from 'svelte/events';
import QRCode from 'svelte-qrcode';

let value = $state();


onMount(() => {
    const button = document.querySelector('button');
    const input = document.querySelector('input');
    const resultDiv = document.querySelector('.Result');
    button.addEventListener('click', () => { 
        console.log('Button clicked');
        const userInput = input.value;
        value = userInput;
    });
});
</script>

<main>
    <h1>
        Quicklink
    </h1>
    <div class="user_input">
        <input type="text" placeholder="Skriv inn noe her...">
        <button type="submit">Generer</button>
    </div>
    <div class="Result">
            <p>Resultat vil vises her...</p>
            
            <QRCode {value} />
    </div>
</main>


<style>

</style>