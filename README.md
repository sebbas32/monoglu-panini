# Álbum Tracker — Panini FIFA World Cup 2026 🏆

Una app de **una sola página**, **100 % offline** y **sin dependencias externas** para llevar el control de tu colección del álbum Panini del Mundial 2026 (las **980 láminas**: 20 especiales + 48 selecciones × 20).

Todo —el código, los datos de las 980 láminas y la tipografía— vive dentro de `index.html`. No necesita internet, ni servidor, ni instalar nada.

---

## Cómo usarla

1. Abre **`index.html`** con doble clic (se abre en tu navegador).
2. Marca lo que vas teniendo. ¡Listo!

### Qué puedes hacer

- **Marcar una lámina** → toca la tarjeta o el botón **“+ Tengo”**.
- **Repetidas** → con la lámina ya marcada, usa **+ / −** para subir/bajar la cantidad. Las repetidas se resaltan en rosa y muestran “+N repe”.
- **Quitar** → toca de nuevo la tarjeta (o baja con **−** hasta 0).
- **Buscar** (caja superior, español o inglés):
  - por número → `ARG17`, `BRA1`, `FWC15`
  - por jugador → `messi`, `mbappe`, `cristiano`
  - por selección → `brazil` / `brasil`, `corea`, `inglaterra`
  - por tipo → `escudo`, `equipo`, `historia`, `anfitrión`
  - combinada → `brazil escudo`, `brasil 1994`
- **Filtros rápidos** (chips): Todas · Las que tengo · Me faltan · Repetidas · Foil ✨
- **Saltar a una selección** → toca su bandera en la fila de navegación.
- **Reporte** (botón 📋):
  - *Me faltan* → lista agrupada por selección, lista para **copiar** o **imprimir** (ideal para llevar al kiosco).
  - *Repetidas* → tus duplicados para **cambiar**.
- **Editar nombres** (botón ✏️) → toca el nombre de cualquier lámina y corrígelo contra tu álbum físico. Se guarda solo y se incluye al exportar.
- **Exportar / Importar** (⬇️ / ⬆️) → guarda un respaldo `.json` de tu colección y restáuralo en cualquier dispositivo.
- **Reset** (♻️) → borra todo el progreso (pide confirmación).

### Sobre el guardado

Tu progreso se guarda automáticamente en el navegador (`localStorage`) en el mismo dispositivo y navegador. Para mover tu colección a otro equipo —o como respaldo seguro— usa **Exportar** y luego **Importar**.

> Nota: si abres el archivo dentro de un visor en una ventana “sandbox” (por ejemplo, una vista previa embebida), puede que el guardado automático no persista. Abriéndolo de forma normal en tu navegador o publicándolo en GitHub Pages, funciona sin problema.

---

## Subirla a GitHub Pages

1. Crea un repositorio nuevo en GitHub y sube `index.html` (y este `README.md` si quieres).
2. En el repo: **Settings → Pages**.
3. En *Build and deployment → Source*, elige **Deploy from a branch**.
4. Branch: `main` y carpeta `/ (root)` → **Save**.
5. En ~1 minuto tendrás tu app en `https://TU-USUARIO.github.io/TU-REPO/`.

Como es un único archivo estático, también puedes hostearla en Netlify, Vercel, Cloudflare Pages o cualquier hosting estático arrastrando `index.html`.

---

## Sobre los datos

- Estructura: **980 láminas** = 20 especiales (logo Panini, emblema, mascotas, lema, balón, 3 países anfitriones y 11 de *Historia del Mundial*) + 48 selecciones × 20 (1 escudo *foil*, 1 foto de equipo y 18 jugadores). En total **68 láminas foil**.
- **Correcciones aplicadas** a erratas de código de las fuentes públicas, para que el agrupado por selección funcione bien:
  - Suiza: `SWI9 → SUI9` (Granit Xhaka) y `SWI20 → SUI20` (Zeki Amdouni).
  - Arabia Saudita: `KAS12 → KSA12` (Nasser Aldawsari).
- Los **nombres de jugadores** se dejaron tal cual aparecen en el checklist publicado del álbum. Si detectas alguna diferencia con tu álbum físico, **edítala en la app** (botón ✏️) — todo es editable.
- **No incluidas:** las láminas promocionales **Coca-Cola** ni las versiones **“Extra”/parallels**, porque no forman parte de las 980 láminas base del álbum. Si más adelante quieres añadirlas, se pueden incorporar.

---

## Detalles técnicos

- HTML + CSS + JavaScript *vanilla*. Cero librerías, cero llamadas de red.
- Tipografía display **Anton** (SIL Open Font License) embebida como WOFF2 en base64.
- Datos embebidos como objeto JS (no usa `fetch`, por eso funciona también con `file://`).
- Tema: colores vibrantes inspirados en la identidad FIFA World Cup 26™ (magenta → violeta → cian → teal), con tratamiento *holográfico* animado en las láminas foil.

¡A completar el álbum! ⚽
