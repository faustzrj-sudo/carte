# 🪪 Carte Fedeltà — PWA

App per conservare tutte le tue carte fedeltà. Funziona **offline**, nessun account, nessuna pubblicità.

## Come installare

### Su smartphone (Android/iOS)
1. Apri `index.html` su un server locale (o carica i file su hosting)
2. Nel browser appare il banner **"Installa l'app"** — tocca **Installa**
3. L'app apparirà sulla schermata home come un'app normale

### Avvio rapido in locale (con Python)
```bash
cd carte-fidelity
python3 -m http.server 8080
# Apri http://localhost:8080 sul telefono (stessa rete WiFi)
```

### Deploy su hosting gratuito
- **Netlify**: trascina la cartella su netlify.com/drop
- **GitHub Pages**: carica su un repo e abilita Pages
- **Vercel**: `npx vercel` nella cartella

## Struttura file
```
carte-fidelity/
├── index.html      ← App completa
├── manifest.json   ← Config PWA
├── sw.js           ← Service Worker (offline)
└── icons/
    ├── icon-192.png
    └── icon-512.png
```

## Funzionalità
- ✅ Funziona offline (Service Worker)
- ✅ Installabile come app (PWA)
- ✅ Scansione codice a barre/QR con fotocamera
- ✅ Codici a barre e QR visualizzabili in cassa
- ✅ Ricerca rapida
- ✅ Punti fedeltà e note
- ✅ Tema scuro
- ✅ Dati salvati localmente (nessun server)
- ✅ Nessuna pubblicità

## Note sulla scansione
La scansione usa l'API **BarcodeDetector** nativa del browser.
- ✅ Supportata su Android (Chrome, Edge, Samsung Internet)
- ✅ Supportata su iOS 17+ (Safari)
- ❌ Non disponibile su browser desktop (Chrome/Firefox desktop)
  → In questo caso inserire il codice manualmente

## Privacy
Tutti i dati sono salvati **solo sul dispositivo** (localStorage).
Nessun dato viene inviato a server esterni.
