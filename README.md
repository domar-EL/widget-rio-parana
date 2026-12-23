# Widget: nivel del río Paraná en Santa Fe

Widget para embeber por iframe en ellitoral.com. Muestra la altura del Paraná en el
Puerto de Santa Fe, los niveles de alerta y evacuación, y los últimos 30 días.

- `public/` — lo que se publica (Cloudflare Pages, directorio de salida `public`, sin build).
- `scripts/actualizar.mjs` — baja la serie 30 del INA y escribe `public/datos.json`.
- `.github/workflows/actualizar.yml` — corre el script cada 30 minutos y commitea solo si el dato cambió.
- `disparador/` — Worker de Cloudflare que dispara ese Action cada 30 minutos (el cron de GitHub
  se atrasa horas; queda como respaldo). Usa el secreto `GITHUB_TOKEN`: token fine-grained con
  acceso solo a este repo y permiso Actions: write. Publicar con `npx wrangler deploy` desde `disparador/`.
- `donweb/` — tarea de un hosting de Donweb en Argentina que publica en santafe.com.ar la tabla de alturas de
  Prefectura; el Action la lee y la guarda en `fuentes/prefectura.json` (Prefectura no responde a GitHub). Así el
  widget de Santa Fe y las tablas del Paraná y del Uruguay muestran el último registro del día y no solo
  la lectura de las 0:00. Ver `donweb/LEEME.md`. `mac/` y `linux/` hacían lo mismo solo para Santa Fe.

Los lectores nunca consultan al INA: leen `datos.json` desde el CDN.

## Embed

```html
<iframe src="https://widget-rios.ellitoral.com/" width="100%" height="340" loading="lazy"
  style="border:0" title="Nivel del río Paraná en Santa Fe — El Litoral"></iframe>
```

Tema oscuro: `?theme=dark`. Ancho mínimo recomendado: 300 px.

### Ríos (Paraná + Salado en Santo Tomé y Recreo)

```html
<iframe src="https://widget-rios.ellitoral.com/rios" width="100%" height="450" loading="lazy"
  style="border:0" title="Altura de los ríos en Santa Fe — El Litoral"></iframe>
```

Lee `public/rios.json`. Si una estación no tiene lecturas nuevas hace 2 días o más, la fila se
muestra en gris, en pasado y con la antigüedad del dato.

Para sacar estaciones: `?ocultar=puerto-de-santa-fe` (nombre de la estación sin tildes y con guiones;
varias separadas por coma). Se puede combinar con `&theme=dark`.

### Tablas para ellitoral.com/servicios/clima/altura_rios

Reemplazan los tres iframes de Datawrapper (mismas estaciones). El bloque completo de la página,
con el widget de ríos y las tres tablas, está en `pagina-altura-rios.html`: su script ajusta cada
iframe al alto que informa el widget (mensaje `datawrapper-height`). Prueba local: `prueba-tablas.html`.

Lee `public/tablas.json`: Paraná, Paraguay, Iguazú y Salado de las tablas diarias del CIM (FICH-UNL);
Uruguay de las series de Prefectura en el INA. Desde GitHub no se llega a Prefectura ni al mapa de la
provincia. Las del CIM son páginas HTML, no APIs: si cambian o no responden, se conserva el último dato.
Durante el día, Paraná y Uruguay toman el último registro de Prefectura que sube `donweb/`, con su
fecha y hora por puerto.

## Aviso de fallas

Si una fuente cambia de formato o de dirección (responde 404), un dato queda con 2 días o más sin actualizarse o el script falla,
la Action abre un issue (etiqueta `alerta-datos`) que menciona a @mserra-dev, lo actualiza mientras
dura y lo cierra sola cuando se resuelve. Los cortes de conexión sueltos no avisan: se conserva el
último dato. Para probarlo: Actions → Actualizar dato del INA → Run workflow con «probar_aviso».

## Probar local

```bash
node scripts/actualizar.mjs
python3 -m http.server 8765
```

Abrir `http://localhost:8765/prueba.html`.

Fuente: INA (SIyAH) / Prefectura Naval Argentina.
