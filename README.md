# PrimeSync Research

**Costas trova il segnale. PrimeSync riprova quelli che Costas aveva quasi trovato.**
*Costas finds the signal. PrimeSync retries the ones Costas almost found.*

Spazio web di **PrimeSync V19**, il secondo tentativo selettivo di decodifica FT8 in
[Decodium 4.0 Core Shannon](https://github.com/iu8lmc/Decodium-4.0-Core-Shannon),
ramo [`ft8-primesync-v19`](https://github.com/iu8lmc/Decodium-4.0-Core-Shannon/tree/ft8-primesync-v19).

PrimeSync non cambia la sequenza Costas 3-1-4-0-6-5-2 né il percorso normale: raccoglie i
candidati scartati per CRC con 6–14 riscontri Costas e li riprova (max 48, ~500 ms, processo
isolato) con un punteggio coerente che usa la fase. Opt-in:
`DECODIUM_FT8_PRIMESYNC_V19=1`. Variante di ricerca Riemann (griglia pendenze dagli zeri di
zeta): `DECODIUM_FT8_PRIMESYNC_RIEMANN=1`, default invariato.

## Contenuti / Contents

- `index.html` — pagina bilingue IT/EN / bilingual page
- `PrimeSync-Bollettino-Tecnico.pdf` — bollettino tecnico con le formule / technical bulletin
- `PrimeSync-video-IT.mp4` / `PrimeSync-video-EN.mp4` — video spiegati (~10 min)
- `PrimeSync-Bollettino-Tecnico.md`, `PrimeSync-vs-Costas.md`,
  `PrimeSync-Riemann-ipotesi.md`, `PrimeSync-Riemann-codice.md` — documenti

Codice e documenti sul ramo:
<https://github.com/iu8lmc/Decodium-4.0-Core-Shannon/tree/ft8-primesync-v19/doc/primesync>

## Crediti / Credits

Martino Merola **IU8LMC** · Decodium, con Salvatore Raccampo 9H1SR.
Invenzione tecnica da dimostrare con le misure — prova A/B in corso (dicembre 2026).
73 de IU8LMC
