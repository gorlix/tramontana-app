<picture><source media="(prefers-color-scheme: dark)" srcset="immagini/copertina-it-scuro.webp"><img src="immagini/copertina-it-chiaro.webp" alt="Tramontana. Il nord delle tue giornate. Per te, per la coppia, per la famiglia." width="100%"></picture>

# Tramontana

**Il nord delle tue giornate.** Il calendario per la vita di tutti i giorni: per te, per la coppia, per la famiglia.

**[Scarica per Android](https://github.com/gorlix/tramontana-app/releases/latest)** · **[Debian, Ubuntu e Mint](#installarla-su-debian-ubuntu-e-mint)** · [Ricevi gli aggiornamenti](#ricevere-gli-aggiornamenti-su-android) · [Read this in English](README.en.md)

> **Per entrare serve un invito.** Chiedilo a chi ti ha mandato qui, con l'indirizzo Google che userai.
> Tramontana è una **beta**: funziona, ma può ancora avere difetti.

<p align="center">
<picture><source media="(prefers-color-scheme: dark)" srcset="immagini/giorno-it-scuro.webp"><img src="immagini/giorno-it-chiaro.webp" alt="La giornata sul telefono, con gli impegni ora per ora" width="49%"></picture>
<picture><source media="(prefers-color-scheme: dark)" srcset="immagini/righe-it-scuro.webp"><img src="immagini/righe-it-chiaro.webp" alt="La settimana a righe, con i giorni della visita della nonna racchiusi insieme" width="49%"></picture>
</p>
<p align="center">
<picture><source media="(prefers-color-scheme: dark)" srcset="immagini/famiglia-it-scuro.webp"><img src="immagini/famiglia-it-chiaro.webp" alt="La pagina della famiglia: chi ne fa parte e i calendari in comune" width="49%"></picture>
<picture><source media="(prefers-color-scheme: dark)" srcset="immagini/fare-it-scuro.webp"><img src="immagini/fare-it-chiaro.webp" alt="Le cose da fare, divise tra oggi, questa settimana e quando capita" width="49%"></picture>
</p>

## Che cosa ci trovi

- **I calendari che usi già, vestiti a festa.** Google, iCloud, Outlook e gli altri che usano CalDAV. Finora abbiamo provato a fondo solo Google.
- **La famiglia.** Calendari in comune, e ognuno vede ciò che lo riguarda. Ci sono anche i figli che non usano l'app.
- **Gli impegni e le cose da fare**, uno accanto alle altre, con i promemoria.
- **I compleanni** di chi hai in rubrica, con gli anni che compie e un avviso.
- **Otto widget** per la schermata Home.
- **Sonno, passi e allenamenti** accanto alla giornata, se vuoi. Li legge Connessione Salute (Android 14 o più recente) e restano sul telefono.

<picture><source media="(prefers-color-scheme: dark)" srcset="immagini/computer-it-scuro.webp"><img src="immagini/computer-it-chiaro.webp" alt="La settimana di Tramontana sullo schermo del computer" width="100%"></picture>

## Ricevere gli aggiornamenti su Android

Il modo più comodo è Obtainium: controlla se è uscita una versione nuova e ti avvisa.

1. Installa Obtainium da [obtainium.imranr.dev](https://obtainium.imranr.dev/).
2. Aprilo, tocca **Aggiungi app** e incolla questo indirizzo:

   ```text
   https://github.com/gorlix/tramontana-app
   ```

3. Tocca **Aggiungi**, poi **Installa**. La prima volta Android ti chiede se Obtainium può installare app: consentilo.

## Installarla a mano su Android

Apri l'[ultima versione](https://github.com/gorlix/tramontana-app/releases/latest) e scarica il file che finisce con `-android.apk`. Per aggiornarla, installa la versione nuova sopra quella che hai: non disinstallare niente.

Serve un telefono Android a 64 bit: quasi tutti quelli dal 2017 in poi. Con le versioni di Android più vecchie della 16 non l'abbiamo ancora provata.

## Installarla su Debian, Ubuntu e Mint

Serve un computer a 64 bit. Anche qui si entra solo su invito.

1. Apri l'[ultima versione](https://github.com/gorlix/tramontana-app/releases/latest) e scarica il file che finisce con `-linux.deb`.
2. Aprilo con due clic e scegli **Installa**. Se preferisci il terminale, vai nella cartella dove l'hai scaricato e scrivi:

   ```text
   sudo apt install ./nome-del-file.deb
   ```

**Su Linux l'app non si aggiorna da sola e non ti dice quando esce una versione nuova.** Ogni tanto torna qui: se c'è una versione nuova, installala sopra quella che hai.

## Controllare che il file sia il nostro

Ogni versione ha un file `SHA256SUMS` con le impronte dei file da scaricare, quello per Android e quello per Linux. Il certificato con cui firmiamo l'app per Android ha questa impronta SHA-256, sempre la stessa:

```text
9bb563af95a374bc4f99282b8b85dbc96252ffcf1a68be9447881a76e6ba58b9
```

## Codice

Qui trovi solo l'app, versione per versione. Il codice sorgente per ora non è pubblico.
