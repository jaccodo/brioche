# Brioche

App (PWA) per segnare ogni giorno quante brioche arrivano da ogni pasticcere, con le note, e vedere totali e statistiche.

- **Voci del giorno**: Dolci Tentazioni · Edicolè (bolla e totali) · Congelato · Ricotte · Mignon · Totale · Note.
  Per aggiungere o rinominare una voce: costanti `VOCI` e `PAST` in `index.html`.
- **Giorni**: tabella del mese; tocca il titolo (o pizzica, o Ctrl+rotella) per passare ad anno e anni.
- **Riepilogo**: totale di ogni pasticcere nel mese/anno, tabella di tutti i mesi, note del mese.
- **Statistiche**: media al giorno, giorno record, confronto col periodo prima, quante in bolla per Edicolè, media giornaliera, mensile e annuale, andamento dell'anno mese per mese,
  minimo/massimo per pasticcere, media per giorno della settimana, andamento.

Dati: Firestore (stesso progetto delle altre app), collezione `brioche_giorni`, un documento per giorno (`AAAA-MM-GG`)
con i campi `dt, cb, ct, du (Congelato), ri, mi, note`. Accesso con Google, solo gli account abilitati nelle regole.

Prova sul PC: `node server.js` → http://localhost:5178/?prova (numeri inventati, solo nel browser).
