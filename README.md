# Bon dia cada dia

Galeria de postals per dir bon dia, bona nit o felicitar les festes, en català i castellà. Sense anuncis.

**[Obre l'app](https://marti-pons.github.io/bon-dia/)**

Va néixer per a la meva àvia, que cada dia envia imatges de bon dia a les amigues: obrir, tocar una imatge i enviar-la.

## Què fa

- Les imatges canvien cada dia segons la data, l'estació i el calendari de festes.
- Es dibuixen al mateix mòbil: no hi ha servidor ni es recull cap dada.
- El botó **Envia** obre el menú de compartir del mòbil, per triar WhatsApp o qualsevol altra app.
- Es pot instal·lar a la pantalla d'inici i funciona sense connexió.

## Instal·lar-la

- **Android (Chrome):** obre l'enllaç i toca **Instal·la l'app**. Si el botó no surt, menú ⋮ → *Afegeix a la pantalla d'inici*.
- **iPhone (Safari):** botó de compartir → *Afegeix a la pantalla d'inici*.

Si l'enllaç s'obre dins de WhatsApp, cal obrir-lo al navegador.

## Detalls tècnics

- HTML, CSS i JavaScript sense dependències ni compilació.
- Cada postal es dibuixa amb Canvas. L'atzar surt d'una llavor calculada amb la data: el mateix dia surten les mateixes imatges a tots els mòbils.
- Les festes mòbils (Carnaval, Pasqua i el dia de la mare) es calculen per a cada any.

## Fitxers

- `index.html`: pantalla, textos i calendari
- `art.js`: els dissenys
- `assets.js`, `fonts.css`: objectes 3D i lletres (vegeu `LLICENCIES.txt`)
- `sw.js`, `manifest.webmanifest`: instal·lació i ús sense connexió

Feta amb l'ajuda de Claude.
