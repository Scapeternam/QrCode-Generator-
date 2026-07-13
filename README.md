# QR Code Generator

Générateur de QR code minimaliste et performant. Colle une URL ou n'importe quel lien, tu obtiens un QR code téléchargeable en PNG.

## Stack

- **React 19** + **TypeScript**
- **Vite** (bundler)
- **Tailwind CSS v4** (styling)
- **qrcode** (encodage QR)

## Lancer le projet

```bash
npm install
npm run dev
```

Puis ouvre [http://localhost:5173](http://localhost:5173).

## Build production

```bash
npm run build
npm run preview
```

## Structure

```
src/
├── components/
│   ├── QRInput.tsx      # Champ texte avec debounce 300ms
│   └── QRDisplay.tsx    # Canvas QR + téléchargement PNG
├── App.tsx              # Assemblage, layout centré
├── index.css            # Tailwind + reset dark
└── main.tsx             # Entrypoint React
```
# QrCode-Generator-
