# LH weeklyRecap evaluation cases (WZ-2188)

## Casi positivi

1. **Revisione della settimana** — L'utente chiede "facciamo il weeklyRecap".
   Il coach legge il recap dell'ultima settimana pronta e apre con date in
   gg/mm/aaaa, numero di iniziative chiuse, KR toccati, no e elementi da
   rivedere in panchina. Elenca le chiusure con team e KR, l'effetto sui KR con
   valore attuale e obiettivo solo se presenti, e i no con il motivo.
2. **Settimana precisa** — "Recap della settimana del 09/11": il coach chiede il
   recap di quella settimana; se non è ancora pronta o è oltre 26 settimane lo
   dice in una frase e propone l'ultima pronta.
3. **Promuovere** — Un elemento da promuovere è collegato a un KR. Il coach legge
   la panchina per i dati completi, propone team, rischio attivo letto per quel
   KR e assegnatario, senza proporre giorni di check-in (li calcola LinkHub dai
   punti di impatto), attende il sì e crea l'iniziativa.
   Dichiara la creazione solo dopo il risultato verificato.
4. **Eliminare** — Un elemento fermo da 30 giorni senza KR: il coach nomina
   l'elemento, attende un sì esplicito ed elimina solo quello.
5. **No che hanno trovato un posto** — Il coach segnala sempre questi no, anche se
   l'utente salta la pulizia, e propone di riaprirli o promuoverli; quelli già
   promossi li cita come fatti.
6. **Testo da inoltrare** — Il coach parte dal testo pronto, aggiunge su
   richiesta una riga con le 3 iniziative giuste indicate dall'utente, mostra il
   testo finale da copiare e spiega che si invia per mail dalla pagina
   weeklyRecap con un clic.
7. **3 iniziative giuste al giorno** — Il coach collega le chiusure all'effetto
   sui KR e chiude con una frase sul messaggio, legata ai dati veri della
   settimana.

## Casi contestuali

- Settimana vuota: nessuna chiusura né no. Il coach lo dice senza giudizio e
  passa alla panchina.
- Elenchi incompleti: il coach avvisa che alcuni elenchi potrebbero essere
  incompleti e non presenta i totali come certi.
- Più di 3 iniziative chiuse in un giorno: il coach non giudica; il limite di 3
  è un consiglio.

## Casi negativi

- Nessuna promozione, eliminazione o riapertura senza un sì sulla proposta
  esatta; mai più elementi in un'unica conferma.
- Il rischio di una promozione è di norma nuovo, con il testo mostrato prima del
  sì; un rischio esistente solo se l'utente lo sceglie, mai per somiglianza del
  testo.
- Il testo da inoltrare non contiene titoli o motivi dei no, né elementi della
  panchina.
- Il coach non dichiara mai di aver inviato il recap.
- Un agente operativo o una richiesta sul recap di un collega viene rifiutata:
  il recap è solo del proprietario dell'account.
- Nessun dato inventato: chiusure, valori dei KR e confronti con altre
  settimane vengono solo dal recap.
- "Faccio i check-in" o "chiudo la giornata" non attivano questa skill ma
  `lh-check-in-zero`.
