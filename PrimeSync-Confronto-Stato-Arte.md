# PrimeSync e stato dell'arte FT8: il confronto / PrimeSync and the FT8 state of the art: the comparison

**23 dicembre 2026 · Martino Merola IU8LMC (intuizione e direzione) e Salvatore Raccampo 9H1SR (codice Decodium), con assistenza di intelligenza artificiale dichiarata come strumento.**
**23 December 2026 · Martino Merola IU8LMC (intuition and direction) and Salvatore Raccampo 9H1SR (Decodium code), with AI assistance declared as a tool.**

Documento completo in italiano (PDF, 10 pagine): `PrimeSync-Confronto-Stato-Arte.pdf`. Qui sotto la sintesi completa in italiano e in inglese, con la stessa conclusione graduata: nessun primato mondiale e nessuna scoperta scientifica sono affermati come fatti.
Full document in Italian (PDF, 10 pages): `PrimeSync-Confronto-Stato-Arte.pdf`. Below is the complete summary in Italian and English, with the same graded conclusion: no world first and no scientific discovery are claimed as facts.

## Italiano

**Verdetto in una frase.** PrimeSync è un secondo tentativo selettivo che, in prove live del 23 dicembre 2026, ha recuperato messaggi FT8 veri che il decoder principale aveva scartato. Ogni suo componente singolo esiste già nella letteratura e nei decoder noti; la combinazione come stadio separato post-scarto non risulta documentata nei decoder FT8 pubblici esaminati. Primato mondiale, percentuale di guadagno e superiorità sugli altri decoder non sono dimostrati: servono prove A/B sullo stesso audio.

**Cosa fa.** PrimeSync non cambia il protocollo FT8 né la sequenza Costas 3-1-4-0-6-5-2. Lavora dopo il decoder principale: prende i candidati già trovati in tempo/frequenza ma scartati perché non passano CRC/LDPC, li riprova con un punteggio coerente di fase e deriva su griglia di pendenze, con budget di calcolo riservato, e aggiunge solo messaggi nuovi. Non è il Costas a non ricevere questi segnali: Costas li intravede, il decoder principale li scarta al controllo CRC. La variante Riemann (opt-in, griglia dalle spaziature degli zeri zeta) misurata contribuisce quasi nulla (AUC +0,0003…+0,0009): ispirazione, non prova.

**Prove live 23 dicembre 2026 (FT8 20 m, pulsante On/Off vicino a LDPC).** ON 5 minuti: +8 messaggi veri (DL2BS, LZ2EW, PC6REMOTE, F5MOO; log 273→281). OFF 5 minuti: 0, log fermo a 281 mentre Decodium decodificava. ON successivo: +7 (R7OV, DL3CY, RD7LC, PH26XMAS, EX7CQ; totale 288). Dimostrano che il meccanismo funziona in aria vera; non dimostrano una percentuale di guadagno (il log conta solo i recuperi, non il totale) né sono un A/B sullo stesso audio (blocchi successivi, propagazione variabile). Le A/B precedenti alle correzioni davano prime_added=0 e vanno rimisurate su WAV di stazione.

**Cosa esiste già.** WSJT-X: ricerca Costas (sync8), metriche morbide a blocchi coerenti 1/2/3 simboli, LDPC belief propagation + OSD, deep decode, decodifica a priori a1–a8 (a7/a8 list decoding), sottrazione SIC multi-pass. JTDX: stessa catena spinta più a fondo, fino a 6 passaggi SWL, soglie basse, riallineamento tempo/frequenza, ALLCALL, OSD; fork 2026 con ensemble di perturbazioni e benchmark su WAV (numeri loro, non confrontabili direttamente). MSHV: innovazione operativa multi-stream in trasmissione, ricezione essenzialmente tipo WSJT. WSJT-X Improved: decoder multithread MTD unito allo standard, claim degli autori. ft8_lib: base embedded pulita, Costas + LLR + LDPC + cancello CRC, senza AP né sottrazione spinta. Letteratura generale: OSD (Fossorier–Lin), CRC-aided list decoding (Zhou–Lentmaier 2019), SIC, sincronizzazione coerente dai pilot, ensemble con perturbazioni. Ogni componente singolo di PrimeSync ha precedenti chiari.

**Cosa sembra nuovo, da verificare.** Il retry mirato e selettivo solo sugli scartati post-CRC/LDPC, riordinati/riallineati con punteggio coerente fase/deriva, budget riservato, soli messaggi nuovi, pulsante On/Off e log dei recuperi con testo. Attenzione alla sovrapposizione: AP a7/a8, deep decode, ensemble e OSD profondo potrebbero recuperare alcuni degli stessi messaggi.

| Aspetto | PrimeSync/Decodium | WSJT-X | JTDX | MSHV | WSJT-X Improved | ft8_lib |
|---|---|---|---|---|---|---|
| Retry post-CRC mirato | Sì, solo scartati, solo nuovi | Non come stadio separato | Non come stadio separato | No | No | No |
| Punteggio fase/deriva | Griglia pendenze, Riemann opt-in | Stima tempo/freq | Riallineamento t/f | Base | Come WSJT-X | Fine sync base |
| Sottrazione/multi-pass | No, lavora sugli scartati | Sì, SIC | Sì, fino a 6 pass | Base | Stadi MTD | No di serie |
| AP | Non è il meccanismo | a1–a8 | Known-call/ALLCALL | Limitato | a8 parziale | No |
| Prove pubblicate | Live 23/12/2026 ON +8/+7, OFF 0 | Paper QEX, uso mondiale | Benchmark fork su WAV | Uso operativo | Claim autori | Codice aperto |
| Limiti | Niente % né A/B stesso WAV | Soglia ~−21 dB, AP con falsi | CPU, duplicati | RX non innovativo | Claim non indipendenti | Niente AP/sottrazione |

**Conclusione graduata.** *Provato:* in live FT8 20 m il 23/12/2026 PrimeSync ha recuperato messaggi veri scartati dal decoder principale (ON +8, OFF 0, ON +7, totale log 288). *Probabile:* la combinazione come stadio separato post-scarto è nuova tra i decoder FT8 pubblici esaminati; i componenti singoli non lo sono. *Da dimostrare:* guadagno percentuale, unicità rispetto a WSJT-X/JTDX/Improved sullo stesso audio, tasso di falsi, primato o novità legale. Prossimi passi: A/B sullo stesso WAV contro i decoder aggiornati con falsi contati, log del totale decodifiche, dataset WAV pubblici riproducibili, ricerca sistematica letteratura/brevetti, pseudocodice e complessità, replicazione indipendente.

**Bibliografia essenziale.** Franke, Somerville, Taylor, "The FT4 and FT8 Communication Protocols", QEX 2020 (citato senza link: URL Princeton non raggiungibile alla verifica). WSJT-X release notes: https://wsjt.sourceforge.io/Release_Notes.txt · WB2FKO, "Synchronization in FT8", DCC 2019 · CE3TSK, decoder FT8 JTDX (terzi, non revisione paritaria): https://www.ce3tsk.com/FT8_DECODER.pdf · ft8_lib: https://github.com/kgoba/ft8_lib · Zhou–Lentmaier, CRC-aided OSD, CISS 2019, DOI 10.1109/CISS.2019.8693053 · BP list OSD polare: https://arxiv.org/pdf/2102.07994

## English

**Verdict in one sentence.** PrimeSync is a selective second attempt that, in live tests on 23 December 2026, recovered real FT8 messages the main decoder had rejected. Every single component already exists in the literature and in known decoders; the combination as a separate post-rejection stage is not documented in the public FT8 decoders examined. A world first, a percentage gain and superiority over other decoders are not demonstrated: same-audio A/B tests are needed.

**What it does.** PrimeSync changes neither the FT8 protocol nor the Costas sequence 3-1-4-0-6-5-2. It works after the main decoder: it takes candidates already found in time/frequency but rejected for failing CRC/LDPC, retries them with a coherent phase-and-drift score over a slope grid, with a reserved compute budget, and adds only new messages. Costas does glimpse these signals; the main decoder rejects them at the CRC check. The opt-in Riemann variant (grid from zeta-zero spacings) measured almost no contribution (AUC +0.0003…+0.0009): inspiration, not proof.

**Live tests, 23 December 2026 (FT8, 20 m, On/Off button next to LDPC).** ON 5 minutes: +8 real messages (DL2BS, LZ2EW, PC6REMOTE, F5MOO; log 273→281). OFF 5 minutes: 0, log stuck at 281 while Decodium kept decoding. Next ON: +7 (R7OV, DL3CY, RD7LC, PH26XMAS, EX7CQ; total 288). This shows the mechanism works on air; it does not show a percentage gain (the log counts recoveries only, not total decodes) and it is not a same-audio A/B (successive blocks, changing propagation). Earlier A/B tests, before the fixes, gave prime_added=0 and must be re-measured on station WAVs.

**What already exists.** WSJT-X: Costas search (sync8), soft metrics with 1/2/3-symbol coherent blocks, LDPC belief propagation + OSD, deep decode, a priori decoding a1–a8 (a7/a8 list decoding), SIC subtraction multi-pass. JTDX: the same chain pushed further, up to 6 SWL passes, low thresholds, time/frequency realignment, ALLCALL, OSD; 2026 forks with perturbation ensembles and WAV benchmarks (their numbers, not directly comparable). MSHV: operational multi-stream innovation in transmission, essentially WSJT-like reception. WSJT-X Improved: multithreaded MTD decoder merged with the standard one, authors' claims. ft8_lib: clean embedded baseline, Costas + LLR + LDPC + CRC gate, no AP or strong subtraction. General literature: OSD (Fossorier–Lin), CRC-aided list decoding (Zhou–Lentmaier 2019), SIC, coherent synchronisation from pilots, perturbation ensembles. Every single PrimeSync component has clear precedents.

**What looks new, to be verified.** The targeted, selective retry only on post-CRC/LDPC rejects, re-ranked/realigned with a coherent phase/drift score, reserved budget, new messages only, On/Off button and recovery log with message text. Beware overlap: AP a7/a8, deep decode, ensembles and deep OSD might recover some of the same messages.

| Aspect | PrimeSync/Decodium | WSJT-X | JTDX | MSHV | WSJT-X Improved | ft8_lib |
|---|---|---|---|---|---|---|
| Targeted post-CRC retry | Yes, rejects only, new only | Not as separate stage | Not as separate stage | No | No | No |
| Phase/drift score | Slope grid, Riemann opt-in | Time/freq estimate | t/f realignment | Basic | As WSJT-X | Basic fine sync |
| Subtraction/multi-pass | No, works on rejects | Yes, SIC | Yes, up to 6 passes | Basic | MTD stages | Not by default |
| AP | Not its mechanism | a1–a8 | Known-call/ALLCALL | Limited | Partial a8 | No |
| Published evidence | Live 23 Dec 2026 ON +8/+7, OFF 0 | QEX paper, worldwide use | Fork WAV benchmarks | Operational use | Authors' claims | Open code |
| Limits | No % or same-WAV A/B yet | ~−21 dB threshold, AP false decodes | CPU, duplicates | RX not innovative | Non-independent claims | No AP/subtraction |

**Graded conclusion.** *Proven:* live on FT8 20 m on 23 Dec 2026 PrimeSync recovered real messages rejected by the main decoder (ON +8, OFF 0, ON +7, log total 288). *Probable:* the combination as a separate post-rejection stage is new among the public FT8 decoders examined; the single components are not. *To be demonstrated:* percentage gain, uniqueness versus WSJT-X/JTDX/Improved on the same audio, false-decode rate, any first or legal novelty. Next steps: same-WAV A/B against updated decoders with false decodes counted, total-decode logging, public reproducible WAV datasets, systematic literature/patent search, pseudocode and complexity, independent replication.

**Key references.** Franke, Somerville, Taylor, "The FT4 and FT8 Communication Protocols", QEX 2020 (cited without link: the Princeton URL was unreachable when checked). WSJT-X release notes: https://wsjt.sourceforge.io/Release_Notes.txt · WB2FKO, "Synchronization in FT8", DCC 2019 · CE3TSK FT8 JTDX decoder (third party, not peer reviewed): https://www.ce3tsk.com/FT8_DECODER.pdf · ft8_lib: https://github.com/kgoba/ft8_lib · Zhou–Lentmaier, CRC-aided OSD, CISS 2019, DOI 10.1109/CISS.2019.8693053 · Polar BP list OSD: https://arxiv.org/pdf/2102.07994
