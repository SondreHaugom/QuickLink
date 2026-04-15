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
            
            <QRCode id="qrcode" {value} />
    </div>
</main>


<style>
main {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    min-height: 100vh;
    background-color: #f5f5f5;
    padding: 20px;
    font-family: 'Segoe UI', Arial, sans-serif;
}

h1 {
    color: #2c3e50;
    font-weight: 300;
    margin-bottom: 30px;
    font-size: 2rem;
}

.user_input {
    display: flex;
    gap: 10px;
    margin-bottom: 20px;
}

.user_input input {
    padding: 10px 15px;
    border: 1px solid #ddd;
    border-radius: 4px;
    font-size: 16px;
    width: 300px;
}

.user_input button {
    padding: 10px 20px;
    background-color: #3498db;
    color: white;
    border: none;
    border-radius: 4px;
    cursor: pointer;
    font-size: 16px;
    transition: background-color 0.2s;
}

.user_input button:hover {
    background-color: #2980b9;
}




</style>