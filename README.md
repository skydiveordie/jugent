# JUG Enterijer — prva strana (demo)

Klasična struktura fajlova:

```
index.html                 glavna strana
support.js                 runtime koji renderuje stranu
image-slot.js              komponenta za slike
assets/                    sve fotografije + logo
_ds/industry-.../          stilovi (styles.css) i komponente
```

## GitHub Pages

1. Napravi repozitorijum i prebaci **sav sadržaj ovog foldera** u koren (zajedno sa folderima `assets` i `_ds`).
2. Settings → Pages → Source: *Deploy from a branch*, Branch `main`, folder `/ (root)` → Save.
3. Link je `https://<korisnik>.github.io/<repo>/`.

Važno: uploaduj cele foldere, ne samo `index.html` — inače neće biti slika ni stilova.

## Lokalno otvaranje

Dupli klik na `index.html` radi u većini slučajeva. Ako ne, pokreni mali lokalni server iz ovog foldera:

```
python3 -m http.server 8000
```
pa otvori `http://localhost:8000`.

## Napomene

- Strana je responzivna; na telefonu je burger meni.
- CTA telefon: 011 347 64 27. Svi brojevi su u kontakt sekciji.
- Kontakt forma je demo — prikazuje potvrdu, ne šalje mejl. Za pravi sajt treba backend ili servis (npr. Formspree).
- Mapa i fontovi se učitavaju sa interneta.
