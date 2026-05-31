# Hanzi 8000

App React/Vite per esercitarsi nella scrittura dei caratteri cinesi su cellulare, tablet o computer.

## Funzioni

- Area di scrittura con griglia e supporto touch/penna/mouse
- Carattere guida in trasparenza
- Pinyin e significato per ogni carattere caricato dal dizionario
- Studio per blocchi da 50, 100 o 200 caratteri
- Filtri: tutti, nuovi, da ripassare, conosciuti
- Ricerca per carattere, pinyin o significato
- Salvataggio locale dei progressi nel browser
- Importazione dizionario CSV/JSON
- Esportazione progressi

## Avvio locale

```bash
npm install
npm run dev
```

Poi apri l'indirizzo mostrato nel terminale, di solito:

```bash
http://localhost:5173
```

## Pubblicazione su GitHub

```bash
git init
git add .
git commit -m "Prima versione Hanzi 8000"
git branch -M main
git remote add origin https://github.com/TUO-UTENTE/hanzi-8000-app.git
git push -u origin main
```

## Pubblicazione su Vercel

1. Vai su Vercel.
2. Clicca su **Add New Project**.
3. Importa il repository GitHub.
4. Framework: **Vite**.
5. Build command: `npm run build`.
6. Output directory: `dist`.
7. Deploy.

## Uso da cellulare

Apri il link Vercel dal telefono. Nella griglia puoi scrivere con dito o pennino.

Su Android/Chrome puoi usare **Aggiungi a schermata Home**.
Su iPhone/Safari puoi usare **Condividi → Aggiungi alla schermata Home**.

## Dizionario

Il pulsante **Carica 8000 caratteri** prova a scaricare un file Unihan con letture Mandarin e definizioni. I significati Unihan sono principalmente in inglese. Puoi aggiungere le tue traduzioni italiane nel campo nota, oppure importare un dizionario CSV/JSON con significati italiani.

Formato CSV consigliato:

```csv
一,yī,uno; singolo; primo
人,rén,persona; essere umano; gente
国,guó,paese; nazione; stato
```

Formato JSON consigliato:

```json
[
  { "char": "一", "pinyin": "yī", "meaning": "uno; singolo; primo" },
  { "char": "人", "pinyin": "rén", "meaning": "persona; essere umano; gente" }
]
```
