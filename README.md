# Mosaico

Aiuto per risolvere il Mosaico della Settimana Enigmistica: definizioni A in griglia, definizioni B in ordine e raggruppate per lunghezza, conteggio delle tessere.

## Usarlo da soli
Doppio clic su `index.html`. I dati restano salvati nel browser di quel computer.

## Metterlo online (GitHub Pages)
1. Carica i file di questa cartella nel repository.
2. Settings > Pages > Source "Deploy from a branch", ramo `main`, cartella `/ (root)`, Save.
3. Dopo un paio di minuti il sito è su `https://TUONOME.github.io/NOMEREPOSITORY/`.

## Attivare la diretta (una volta sola)
1. Vai su https://console.firebase.google.com e crea un progetto (Google Analytics non serve).
2. Nel menu apri Realtime Database (non Firestore) e premi Crea database. Posizione: Belgio (europe-west1). Modalità: bloccata.
3. Nella scheda Regole sostituisci tutto con questo e premi Pubblica:

```json
{
  "rules": {
    "stanze": {
      "$stanza": {
        ".read": "$stanza.length >= 16",
        ".write": "$stanza.length >= 16"
      }
    }
  }
}
```

4. Nella scheda Dati copia l'indirizzo che finisce con `firebasedatabase.app`.
5. Nel sito online premi "Condividi", incolla l'indirizzo, premi "Attiva" e manda il link.

Chi ha il link può leggere e scrivere, quindi mandalo solo a chi gioca con te. Il codice della stanza non va messo nel repository.
