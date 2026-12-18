# MecaTuning & Diagnostics O.Ü.

Web oficial de **MecaTuning & Diagnostics O.Ü.** (publicada en [https://paololucas.github.io/MecaTuning/](https://paololucas.github.io/MecaTuning/)), con configurador interactivo 3D, catálogo comercial, carrito con descuentos de pack/B2B e información técnica del ecosistema **MecaNode + MecaCloud**.

## Estructura del proyecto (GitHub Pages)
- `index.html`: aplicación web SPA con visor 3D interactivo (Three.js), configurador de vehículos, catálogo y packs, calculadora de carrito (B2C y B2B), sección de filosofía/laboratorio CEEI Aragón y contacto.
- `assets/`: imágenes locales optimizadas del hardware **MecaNode**, pruebas en circuito y laboratorio técnico.
- `models/`: 45 modelos 3D en formato `.glb` para el banco de potencia virtual.

## Catálogo oficial (PVP)
- **MecaNode OBD**: 99,00 €
- **MecaEco Map**: 149,00 € (Pack MecaEco: 239,00 €)
- **MecaSport Stage 1**: 199,00 € (Pack Stage 1: 279,00 €)
- **MecaSport Stage 2**: 249,00 € (Pack Stage 2: 329,00 €)
- **Canal B2B Talleres**: 20 % de descuento directo sobre PVP + 5 % rappel trimestral (>15 ops./mes).

## Despliegue en GitHub Pages
1. Sube el contenido de esta carpeta a la rama `main` del repositorio `MecaTuning`.
2. En **Settings → Pages**, selecciona `Deploy from a branch` → rama `main` y carpeta `/ (root)`.
3. Para probar en local: `python -m http.server 8000` dentro de `web_MecaTuning/`.
