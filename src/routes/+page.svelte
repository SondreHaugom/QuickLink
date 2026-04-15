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
* {
    margin: 0;
    padding: 0;
}
main {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    min-height: 100vh;
    background: linear-gradient(135deg, #74b9ff 0%, #0984e3 100%);
    padding: 20px;
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

h1 {
    color: #ffffff;
    font-weight: 600;
    margin-bottom: 40px;
    font-size: 3rem;
    text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.2);
    letter-spacing: -1px;
}

.user_input {
    display: flex;
    gap: 15px;
    margin-bottom: 30px;
    align-items: center;
    background: rgba(255, 255, 255, 0.95);
    padding: 20px;
    border-radius: 15px;
    box-shadow: 0 8px 25px rgba(0, 0, 0, 0.1);
    backdrop-filter: blur(10px);
}

.user_input input {
    padding: 15px 20px;
    border: 2px solid #e1e8ed;
    border-radius: 10px;
    font-size: 16px;
    width: 350px;
    outline: none;
    transition: all 0.3s ease;
    background: #ffffff;
}

.user_input input:focus {
    border-color: #74b9ff;
    box-shadow: 0 0 0 3px rgba(116, 185, 255, 0.2);
}

.user_input button {
    padding: 15px 25px;
    background: linear-gradient(135deg, #74b9ff 0%, #0984e3 100%);
    color: white;
    border: none;
    border-radius: 10px;
    cursor: pointer;
    font-size: 16px;
    font-weight: 600;
    transition: all 0.3s ease;
    box-shadow: 0 4px 15px rgba(116, 185, 255, 0.3);
    text-transform: uppercase;
    letter-spacing: 0.5px;
}

.user_input button:hover {
    transform: translateY(-2px);
    box-shadow: 0 6px 20px rgba(116, 185, 255, 0.4);
    background: linear-gradient(135deg, #0984e3 0%, #74b9ff 100%);
}

.user_input button:active {
    transform: translateY(0);
}

.Result {
    background: rgba(255, 255, 255, 0.95);
    padding: 30px;
    border-radius: 20px;
    box-shadow: 0 10px 30px rgba(0, 0, 0, 0.15);
    text-align: center;
    max-width: 500px;
    width: 100%;
    backdrop-filter: blur(10px);
}

.Result p {
    color: #2c3e50;
    font-size: 18px;
    margin-bottom: 20px;
    font-weight: 500;
}

</style>