# Mi diario de comidas

App instalable (PWA) para registrar desayuno, almuerzo, merienda, cena, actividad física y observaciones, y descargar un informe en PDF para la nutricionista.

## Subirla a GitHub
1. Entrá a github.com y creá un repositorio nuevo (por ejemplo `diario-comidas`), público.
2. Tocá "uploading an existing file" y subí **todos** los archivos de esta carpeta: `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png` y este `README.md`. Confirmá con "Commit changes".
3. Andá a **Settings → Pages**. En "Branch" elegí `main` y la carpeta `/ (root)`, y tocá Save.
   Si el botón Save no se activa, primero elegí `main` en el desplegable que dice `None`. Si `main` no aparece, revisá que los archivos estén en la pestaña Code y que el repositorio sea público.
4. Esperá un par de minutos. Tu app va a estar en `https://TU-USUARIO.github.io/diario-comidas/`.

## Instalarla en el celular
- **Android (Chrome):** abrí el link, menú ⋮ → "Instalar app" (o "Agregar a la pantalla principal").
- **iPhone (Safari):** abrí el link, botón Compartir → "Agregar a inicio".

## Importante
- Los registros se guardan **solo en el dispositivo** donde los cargás. Si borrás los datos del navegador o desinstalás la app, se pierden, y no se sincronizan entre celular y computadora. Descargá el PDF de vez en cuando como respaldo.
- La primera vez necesita internet (para bajar el generador de PDF y la tipografía); después funciona sin conexión.
- Si más adelante cambiás `index.html`, subí también `sw.js` con el número de `V` cambiado (por ejemplo `diario-v4`) para que se actualice en los celulares.
