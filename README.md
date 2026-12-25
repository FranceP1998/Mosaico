# Mosaico

Aiuto per risolvere il Mosaico della Settimana Enigmistica: definizioni A in griglia, definizioni B in ordine e raggruppate per lunghezza, conteggio delle tessere.

## Come funziona
Il sito è sempre in diretta: chiunque apra la pagina vede e modifica gli stessi mosaici. Anche `index.html` aperto dal computer è collegato. La stanza e il database sono scritti in `index.html` (costante `STANZA`).

## Metterlo online (GitHub Pages)
1. Carica i file di questa cartella nel repository.
2. Settings > Pages > Source "Deploy from a branch", ramo `main`, cartella `/ (root)`, Save.
3. Dopo un paio di minuti il sito è su `https://TUONOME.github.io/NOMEREPOSITORY/`.

## Regole di Firebase
Realtime Database > Regole:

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
