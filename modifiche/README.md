# Registro delle modifiche - Casa

App di casa: le cose che tengo in dispensa e quanto le uso.
Niente conteggi di inventario, niente metà mese: qui si registra e basta.

Ogni modifica va scritta qui sotto: cosa è cambiato e perché.

---

## 15 dicembre 2026 - prima versione

Nata da un'anteprima guardata insieme (`anteprima.html`, con dati finti, si può buttare).

Cosa c'è:

- **Tre reparti**: Cibo, Bevande e alcol, Non alimentari.
- **Tipo dentro al reparto**: Pasta, Vino rosso, Birra, Pulizia... Serve per tenere insieme
  le sottomarche (Penne Barilla, Spaghetti De Cecco, Fusilli Garofalo) senza fare una lista piatta.
  Il campo è libero, con il suggerimento di quelli già usati.
- **Quantità** con più e meno, come nel conteggio del lavoro.
- **Tasto "Usato"**: segna la data e scala di uno. C'è l'annulla nel messaggino, se parte per sbaglio.
- **Soglia "avvisami sotto"**: quando la quantità ci scende, la voce finisce nella Spesa.
- **Scadenza**: mostra "ancora buono, X gg" (solo entro due mesi), "scade oggi", "scaduto da X gg".
  Scaduto = va nella spesa come se fosse finito.
- **Spesa**: cosa manca e cosa sta per scadere. Si aggiunge col + e sparisce da sola.
- **Usi**: usi del mese, andamento degli ultimi 6 mesi, consumo per reparto e per tipo
  (ultimi 30 giorni), classifica di sempre, e cosa è fermo da più tempo.
- **"Salva e un'altra"**: tiene reparto, tipo e unità, per infilare dieci tipi di pasta di seguito.
- Chiaro/scuro, installabile sul telefono, funziona senza internet.

Scelte fatte:

- **I dati stanno nel telefono** (localStorage), non su internet. Restano a app chiusa.
  Se si cancellano i dati del browser si perde tutto: per ora non c'è un backup.
- **La data è quella del telefono**, non quella UTC: altrimenti dopo mezzanotte
  segnava il giorno prima e i mesi del grafico risultavano sfasati.
- **Niente sessioni di conteggio**: le quantità si modificano quando capita, non c'è
  un inventario da aprire e chiudere.

Da decidere insieme:

- Backup dei dati (un file da salvare e ricaricare).
- Se pubblicarla come il Gestionale, per averla sul telefono via link.

---

## 15 dicembre 2026 - filtri in alto e avvisi

Guardate insieme tre grafiche nuove (`anteprima-grafica.html`, si può buttare).
Andrea ha scelto di **tenere la grafica di adesso** e di prendere solo due cose da quelle:

- **I tre numeri in cima alla Dispensa**: da comprare, in scadenza (entro 30 giorni),
  usi del mese. Sono anche tasti: il primo mostra solo quello che manca, il secondo
  solo quello che sta scadendo, il terzo apre la pagina Usi.
- **I filtri a pasticca**: prima riga Tutto / Cibo / Bevande e alcol / Non alimentari,
  e scegliendo un reparto compare la seconda riga con i suoi tipi (Pasta, Salse, Birra...).
  Servono a vedere una cosa per volta quando le voci diventano tante.

Tolto il vecchio tasto "Da comprare" di fianco alla ricerca: ora lo fa il numero in cima.

Restano com'erano: le linguette Dispensa / Spesa / Usi, i colori, i tag
finito/poco/scade/scaduto e tutto il resto.
