# Brioche

App (PWA) per segnare ogni giorno quante brioche arrivano da ogni pasticcere, con le note, e vedere totali e statistiche.

- **Voci del giorno**: Dolci Tentazioni · Di Colè (in bolla e su foglio) · Dulca · Ricotte · Mignon · Note.
  Per aggiungere o rinominare una voce: costanti `VOCI` e `PAST` in `index.html`.
- **Giorni**: tabella del mese; tocca il titolo (o pizzica, o Ctrl+rotella) per passare ad anno e anni.
- **Riepilogo**: totale di ogni pasticcere nel mese/anno, tabella di tutti i mesi, note del mese.
- **Statistiche**: media al giorno, giorno record, confronto col periodo prima, bolla/foglio di Di Colè,
  minimo/massimo per pasticcere, media per giorno della settimana, andamento.

Dati: Firestore (stesso progetto delle altre app), collezione `brioche_giorni`, un documento per giorno (`AAAA-MM-GG`)
con i campi `dt, cb, cf, du, ri, mi, note`. Accesso con Google, solo gli account abilitati nelle regole.

Prova sul PC: `node server.js` → http://localhost:5178/?prova (numeri inventati, solo nel browser).
