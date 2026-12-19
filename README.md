# Ascolta

Una pagina web con un solo tasto che trasforma in testo, a caratteri molto grandi, quello che viene detto ad alta voce. È pensata per chi sente poco o nulla e fatica con le app complicate: una persona anziana può leggere sullo schermo quello che gli altri le stanno dicendo.

Provala qui: https://mabattag.github.io/Ascolta/

## Come funziona

- Un tasto blu, **Ascolta**: si tocca e si comincia a parlare.
- Le parole compaiono sullo schermo mentre vengono dette, e il testo scorre da solo.
- Lo stesso tasto, diventato rosso, dice **Ferma**: l'ascolto si interrompe e il testo resta da leggere.
- Al successivo **Ascolta** lo schermo si pulisce e si riparte da capo.

Non ci sono menu, impostazioni o account.

## Cosa serve

- Un iPad o un iPhone con **Safari**. Su altri browser può non funzionare. Provata su un iPad con iPadOS 16.7.
- La connessione a internet.
- In Impostazioni → Safari → Microfono: **Consenti**.
- In Impostazioni → Generali → Tastiera: **Abilita dettatura** attiva.

Per avere l'icona sulla schermata Home: apri la pagina in Safari, tocca Condividi e scegli "Aggiungi alla schermata Home".

## Riservatezza

La pagina non salva e non invia nulla per conto suo: il testo esiste solo sullo schermo e sparisce al nuovo ascolto o alla chiusura. Il riconoscimento della voce però è quello di Safari, che per funzionare può mandare l'audio ai server di Apple, come la normale dettatura del dispositivo.

## Limiti

- Il riconoscimento vocale di Safari a volte si ferma dopo una pausa lunga. La pagina lo fa ripartire da sola; se non ci riesce, lo scrive e basta toccare di nuovo **Ascolta**.
- La qualità della trascrizione dipende da Safari e dal microfono: con rumore di fondo o più voci insieme peggiora.
- È un progetto personale, senza garanzie. Non sostituisce un ausilio medico o un servizio professionale di sottotitolazione.

## Usarla per qualcun altro

Tutto sta in un unico file, `index.html`, più l'icona `apple-touch-icon.png`. Puoi copiare il repository, cambiare la dedica scritta sotto il tasto e la lingua (`it-IT` nel codice), e pubblicarlo con GitHub Pages.

## Licenza

Licenza MIT: puoi usare, copiare e modificare liberamente questo progetto, mantenendo la nota di copyright. Il testo completo è nel file `LICENSE`.
