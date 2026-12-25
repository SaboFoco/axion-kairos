# Kairos

Aggiornamenti di Kairos, il modello che l'app Axion AI usa direttamente sull'iPhone.

Ogni versione contiene due file:

- `kairos.json`: numero di versione, novità e impronta SHA-256 del file dei pesi;
- `kairos-N.safetensors`: adattatore LoRA di circa 25 MB, da applicare sopra il modello di partenza.

L'app controlla da sola l'ultima versione, verifica l'impronta e applica l'adattatore. Non serve scaricare niente da qui a mano.

Modello di partenza: [Gemma 4 E4B a 4 bit](https://huggingface.co/lmstudio-community/gemma-4-E4B-it-MLX-4bit) di Google, licenza Apache 2.0, revisione `ce713a0013bb7090305edfb8e3773a07ccae35c1`. Gli adattatori sono una modifica di quel modello e hanno la stessa licenza.
