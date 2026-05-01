
## Table of Contents
- [0.2.4](#024)
  - [Fix](#fix)
  - [Edit](#edit)
  - [New](#new)
- [0.2.3](#023)
  - [New](#new-1)
  - [Fix](#fix-1)
- [0.2.2](#022)
  - [New](#new-2)
  - [Fix](#fix-2)
- [0.2.1](#021)
  - [Fix](#fix-3)
  - [New](#new-3)

# 0.2.4

## Fix

- Corretto lo sfondo nelle impostazioni e nella pagina Info in funzione del tema (chiaro/scuro) del sistema

## Edit

- Modificato il nome delle pagine per renderlo coerente con la Main Page
- Miglioramenti grafici alla Main Page
- Migliorata la visualizzazione del pannello di Teoria in tutta l’applicazione
- Miglioramento al tasto di Teoria: ora è verde e facilmente riconoscibile in ogni modulo!

## New

- Aggiunta la finestra di calcolo e dimensionamento delle tubazioni per **aria compressa**. Attualmente sono supportate l’aria secca e l’aria umida.
- Aggiunta la teoria per la finestra di dimensionamento delle tubazioni con aria compressa.
- Aggiunto il file `pipe_roughness.json` in libreria in cui è riportata la rugosità delle tubazioni: questo file è liberamente personalizzabile dall’utente tramite il Wizard presente in MECHA.
- Aggiunta tubazione di acciaio zincato nel file `piping.json`

# 0.2.3

## New

- Nuova finestra per il calcolo delle tubazioni di recupero condensa comprensiva di pagina di teoria
- Aggiunta la pagina di teoria per la finestra sul dimensionamento delle tubazioni di vapore

## Fix

- Migliorata la visualizzazione delle pagine di teoria

# 0.2.2

## New

- Aggiunta finestra di calcolo delle tubazioni per vapore
- Aggiunto pop-up all’avvio di MECHA che avvisa quando è presente un nuovo aggiornamento

## Fix

- Aggiustata l’unità di misura delle perdite di carico lineari nella finestra “HVAC - Canali”

# 0.2.1

## Fix

- Risolto un bug nel computo tubazioni quando si aggiunge/rimuove una riga
- Risolto un bug nel computo tubazioni: ora premendo TAB la nuova riga viene creata quando si arriva all’ultima colonna

## New

- Aggiunto il calcolo delle proprietà del vapore