# PrimeSync su FT2: misure Monte Carlo a cella — 22 dicembre 2026

Richiesta di Martino IU8LMC: «fammi misure FT2, vediamo FT2 con PrimeSync che
risposte ha, utilizzando anche i WAV che abbiamo su GitHub».

## 1. WAV FT2: non ci sono

- Ricerca codice GitHub `extension:wav user:iu8lmc`: **0 risultati** (rami predefiniti).
- Clone in sola lettura di `iu8lmc/Decodium-4.0-Core-Shannon` (main): gli unici
  WAV sono suoni di allerta in `sounds/` (CQ.wav, DXCC.wav, ecc.) e due fixture
  **FT8** in `tests/bridge_refactor_fixtures/` (`ft8-9h1sr-1300.wav`,
  `ft8-k1abc-1500.wav`). **Nessun WAV FT2, nessuna registrazione off-air.**
- Ricerca web: nessuna registrazione FT2 pubblica scaricabile trovata
  (ft2.it, dx-world, oeradio descrivono il modo, non forniscono WAV).

Conclusione: la misura FT2 su audio reale non è possibile finché Martino non
registra catture FT2 da Decodium. Qui sotto: Monte Carlo a cella analogo alla
serie V5–V19, con verità di terra nota. Dichiarato, non finto audio.

## 2. Struttura FT2 dal codice

Da `Modulator/FtxMessageEncoder.cpp`, `map_ft2_ft4_tones` (Decodium main):

- 103 toni totali: **4 blocchi sync × 4 simboli** alle posizioni 0, 33, 66, 99,
  pattern Costas `icos4a={0,1,3,2}`, `icos4b={1,0,2,3}`, `icos4c={2,3,1,0}`,
  `icos4d={3,2,0,1}`; 87 toni dati (29+29+29). Geometria identica a FT4.
- 4-GFSK, simbolo 24 ms (288 campioni a 12 kHz), spaziatura ≈41,667 Hz,
  banda ≈167 Hz, TX ≈2,47–2,52 s, slot T/R 3,75 s.
- Payload 77 bit, CRC-14, LDPC(174,91): stesso codec FT8/FT4.
- FT8 per confronto: 3 blocchi × 7 simboli (21 sync), simbolo 160 ms.

Differenza chiave: FT2 ha **16 simboli sync contro 21**, in blocchi più corti
(4 contro 7), ma **4 blocchi contro 3**. E a parità di deriva fisica in Hz,
la pendenza di fase per simbolo è 6,67× più piccola (24 ms contro 160 ms).

## 3. Metodo

Porting esplorativo dichiarato del punteggio V19 alla geometria FT2
(`ft2-work/montecarlo_ft2.py`, risultati `ft2-work/results_ft2_mc.json`):

- Cella fissa: uscite complesse di filtro adattato, rumore gaussiano complesso
  unitario, ampiezza A per simbolo, fase globale casuale, pendenza di fase
  δ rad/simbolo. Stesso modello V5–V19.
- Punteggi sugli stessi campioni: **classico** Σ|z|² (energia, analogo metrica
  sync); **V19 adattato** G=4,S=4 (miscela 0,31 allineata / 0,48 comune /
  0,18 indipendente / 0,03 Markov ρ=0,50 con DP esatta su 4 blocchi,
  ampiezze −9/−6/−3 dB pesi 0,25/0,50/0,25, penalità −16A², griglia 17
  pendenze); **V19+Riemann** (griglia zeri zeta); riferimento **geometria FT8**
  G=3,S=7 con la stessa formula.
- Rilevamento a falso allarme nominale **1%/cella**, soglie da 400.000 celle
  di rumore indipendenti, **200.000 celle/scenario**. Falsi allarmi misurati su
  rumore fresco: FT2 classico 1,059%, V19 0,974%, Riemann 0,983%;
  FT8 0,979% / 1,008% / 1,009%. In specifica.
- Scenari: allineata δ=0; pendenza comune U[−1,1]; indipendenti per blocco;
  Markov; deriva fisica Δf = 1 / 3 / 6,63 Hz (δ=2πΔf·Ts). SNR per simbolo
  all'uscita del correlatore −9/−6/−3 dB (primario −6, come V5–V19).
  Nota: Δf è l'offset **residuo dopo la ricerca in frequenza** del decoder,
  non l'offset assoluto; a δ oltre ±π la pendenza aliasa (FT8 Δf=3 Hz:
  δ=3,02 rad, fuori griglia; Δf=6,63 Hz: δ=6,66≡0,38 rad).

## 4. Tabella completa — probabilità di rilevamento % (FA 1%)

### FT2 (4×4)

| SNR/simbolo | Scenario | Classico | V19 | V19+Riemann | V19−classico |
|---|---|---|---|---|---|
| −9 dB | allineata | 3,79 | 8,15 | 8,22 | +4,37 |
| −9 dB | pendenza comune | 3,69 | 6,46 | 6,48 | +2,78 |
| −9 dB | indipendenti | 3,76 | 5,99 | 6,01 | +2,23 |
| −6 dB | allineata | 9,13 | 23,20 | 23,36 | +14,08 |
| −6 dB | pendenza comune | 9,39 | 18,76 | 18,80 | +9,37 |
| −6 dB | indipendenti | 9,21 | 16,32 | 16,38 | +7,11 |
| −6 dB | Markov | 9,27 | 17,19 | 17,24 | +7,92 |
| −6 dB | deriva residua 1 Hz | 9,28 | 22,90 | 23,04 | +13,62 |
| −6 dB | deriva residua 3 Hz | 9,37 | 19,91 | 20,02 | +10,54 |
| −6 dB | deriva residua 6,63 Hz | 9,22 | 12,37 | 12,13 | +3,15 |
| −3 dB | allineata | 29,53 | 61,82 | 62,04 | +32,29 |
| −3 dB | pendenza comune | 29,66 | 54,23 | 54,21 | +24,57 |
| −3 dB | indipendenti | 29,53 | 47,20 | 47,27 | +17,67 |

### FT8 (3×7), stessa formula, riferimento

| SNR/simbolo | Scenario | Classico | V19 | V19+Riemann |
|---|---|---|---|---|
| −9 dB | allineata | 4,23 | 12,83 | 12,88 |
| −9 dB | pendenza comune | 4,29 | 9,10 | 9,15 |
| −9 dB | indipendenti | 4,25 | 7,21 | 7,24 |
| −6 dB | allineata | 11,53 | 37,91 | 38,00 |
| −6 dB | pendenza comune | 11,51 | 28,86 | 28,92 |
| −6 dB | indipendenti | 11,66 | 21,57 | 21,68 |
| −6 dB | Markov | 11,59 | 24,66 | 24,77 |
| −6 dB | deriva residua 1 Hz | 11,75 | 22,57 | 21,83 |
| −6 dB | deriva residua 3 Hz | 11,55 | 1,24 | 1,24 |
| −6 dB | deriva residua 6,63 Hz | 11,69 | 28,71 | 29,06 |
| −3 dB | allineata | 38,04 | 82,45 | 82,49 |
| −3 dB | pendenza comune | 37,98 | 73,72 | 73,83 |
| −3 dB | indipendenti | 38,02 | 61,06 | 61,15 |

Errore standard Monte Carlo a 200.000 prove: ≤0,11 punti percentuali.

## 5. Lettura onesta

**FT2 risponde, e risponde bene a cella fissa — ma meno di FT8 a parità di
SNR per simbolo.** A −6 dB allineata V19 rileva 23,20% in FT2 contro 37,91%
in FT8; il guadagno sul classico è +14,08 punti FT2 contro +26,38 FT8.
Motivo: 16 simboli sync contro 21 e blocchi da 4: meno energia coerente da
sommare. Il punteggio coerente resta comunque 2,5× il classico in FT2
allineata, 1,8× a pendenze indipendenti.

**Il vantaggio FT2 è fisico, non geometrico:** la stessa deriva residua in Hz
produce pendenza 6,67× minore. A Δf=1 Hz FT2 V19 è a 22,90% (quasi allineata)
mentre FT8 cade a 22,57% da 37,91%; a Δf=3 Hz FT2 tiene 19,91%, FT8 crolla a
1,24% (pendenza fuori griglia). Nel decoder vero la ricerca in frequenza
riduce il residuo, quindi questo confronto va letto come robustezza al
residuo, non come prestazione in aria.

**Riemann su FT2: effetto piccolo, stesso segno FT8.** +0,02…+0,22 punti in
quasi tutti gli scenari, −0,24 a deriva 6,63 Hz, −0,02 a −3 dB comune.
Coerente col Monte Carlo FT8 precedente (ΔAUC ≤0,001): non è un miglioramento
annunciabile, è una variante da A/B.

**Cosa NON dimostra:** messaggi decodificati. Come per V5–V19 FT8, rilevamento
a cella fissa ≠ prime_added nel decoder: in FT8 il passaggio cella→decoder ha
dato 0 aggiunte su sintetico e reali. Per FT2 il decoder completo con retry
non è stato portato: mancano (a) raccolta candidati quasi-decodificati FT2,
(b) retry LDPC/OSD nel budget dello slot 3,75 s (molto più stretto: il retry
FT8 costava 0,59–1,36 s su VM), (c) WAV FT2 reali o sintetici da encoder
repo con harness FT2. Il porting del solo punteggio è fatto e misurato qui;
il resto è lavoro da fare con Martino/Salvatore, idealmente su catture FT2
registrate in stazione.

## 6. Conclusione

PrimeSync su FT2, a cella fissa: **funziona come in FT8, con guadagno minore
per simbolo ma maggiore robustezza alla deriva fisica** grazie al simbolo
corto. Se il collo di bottiglia FT2 in aria è la deriva/fading tra blocchi,
FT2 è un terreno più favorevole di FT8 per il punteggio coerente; se è il
budget CPU dello slot corto, è più sfavorevole. La misura decisiva resta:
catture FT2 vere + retry nel decoder, conteggio interventi/recuperi/falsi.

Nessun push GitHub. Artefatti: `ft2-work/montecarlo_ft2.py`,
`ft2-work/results_ft2_mc.json`, clone lettura `ft2-work/decodium-src/`
(codice repo non eseguito).
