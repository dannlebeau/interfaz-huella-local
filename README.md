# Huella Local - Visualización de Proyectos en Chile

Aplicación interactiva para visualizar proyectos comunitarios de Huella Local en un mapa de Chile con filtros jerárquicos por región, provincia y comuna.

## 📁 Estructura del Proyecto

```
interfaz_huella_local/
├── index.html                          # Página principal
├── data/
│   ├── Comunas.geojson                # Límites y jerarquía Región/Provincia/Comuna
│   │                                     (regiones, provincias y comunas se extraen
│   │                                     de acá en tiempo real, no hay JSON aparte)
│   └── proyectos_comunas.json         # 482 proyectos, agrupados por comuna
│                                         (fuente: origen/Resumen_Proyectos_Huella_Local.xlsx)
├── assets/
│   ├── css/
│   │   └── style.css      # Estilos de la aplicación
│   └── js/
│       └── map.js         # Lógica principal del mapa
└── README.md              # Este archivo
```

## ✨ Características

- 🗺️ **Mapa interactivo** centrado en Chile con Leaflet
- 🧭 **7 mapas base** intercambiables (selector arriba a la derecha): Esri
  Satelital (por defecto), Esri Calles, Esri Gris claro, Esri Gris oscuro, Esri
  Topográfico, OpenStreetMap y OpenTopoMap. CARTO se sacó porque ahora exige
  API key; los servicios de Esri usados no la piden
- 🔎 **Buscador** (arriba a la izquierda): mientras se escribe sugiere comunas y proyectos (por nombre o Código FHL) desde los datos propios; con Enter busca además direcciones en Nominatim/OpenStreetMap (gratis, sin API key, limitado a Chile) y acerca el mapa con un marcador
- 📍 **Los 482 proyectos se muestran desde el inicio**, sin necesidad de filtrar
- 🔍 **Filtros jerárquicos**: Región → Provincia → Comuna (acotan qué proyectos se ven). Las opciones se ajustan a lo que hay en pantalla: con cada zoom o desplazamiento solo aparecen las regiones/provincias/comunas con proyectos a la vista, con su cantidad entre paréntesis
- 📍 **Proyectos geolocalizados**, con zoom in automático al pinchar uno (desde el mapa o el sidebar)
- 🧭 **Filtro por zona**: en el Resumen general, pinchar Norte / Centro / Sur / Austral muestra solo esos proyectos (pinchar de nuevo la misma zona vuelve a todos)
- 📊 **Panel derecho "Proyectos en pantalla"** (botón 📊): beneficiarios directos, desglose hombres ♂ / mujeres ♀, beneficiarios por línea de trabajo y la lista de proyectos agrupada por categoría. Todo cuenta solo lo que se ve en pantalla, así que se recalcula con cada filtro, zoom o desplazamiento; al pinchar un proyecto las estadísticas muestran solo ese
- 🔗 **Link a Google Maps** en el popup de cada proyecto, para revisar/corregir su ubicación
- 📷 **Carrusel de fotos** por proyecto (opcional, ver sección "Fotos de proyectos" abajo)
- 📊 **Tooltips** con: nombre, monto, participantes, porcentaje de avance
- 🎨 **Interfaz moderna** con sidebar ocultable
- 📱 **Responsive** para dispositivos móviles

## 🚀 Uso

1. Abre `index.html` en tu navegador — el mapa carga con los 482 proyectos ya visibles como puntos azules
2. (Opcional) Haz click en el botón ☰ para abrir los filtros y acotar la vista:
   - **Región** (se cargan automáticamente las provincias)
   - **Provincia** (se cargan automáticamente las comunas)
   - **Comuna** (selecciona la comuna deseada)
3. Haz click en **Aceptar** para centrar el mapa y filtrar los proyectos, o en **Limpiar** para volver a ver todos
4. Haz click en un proyecto para ver detalles

## 📊 Estructura de Datos

### proyectos_comunas.json

Agrupado por comuna (el nombre debe calzar exacto con la propiedad `Comuna` de
`Comunas.geojson`). Los proyectos sin comuna real identificable en la fuente
(por ejemplo, un estudio a nivel regional) quedan bajo la clave especial
`__sin_comuna__` en vez de perderse. Cuando la fuente no traía un dato, el
campo queda como el string `"S/I"` en lugar de inventarlo. Si en el Excel
viene `NA` (no aplica a ese proyecto) queda como `"N/A"` y la interfaz no
muestra ese dato (ni ese hito en la línea de tiempo).

La interfaz oculta por ahora los tipos `Servicios_Profesionales` y
`Estudios_Territoriales` (constante `TIPOS_OCULTOS` en `map.js`), salvo los
fondos adjudicados: proyectos de "Varias comunas" financiados por MIDESO o
DGA (`FONDOS_ADJUDICADOS` en el script). Esos van en zona `Transversal`, se
muestran siempre y en el popup dicen "Fondo adjudicado", "Monto adjudicado"
y "Habitantes (Censo)". Además colorea
cada proyecto según su línea de trabajo (Inversión Pública, Ejecución de
Obras, Asistencia Técnica).

Coordenadas: se calculan desde `UTM Este` / `UTM Norte` / `UTM Huso` (WGS84)
y se validan contra el polígono de la comuna. `ubicacion_tipo` indica el
resultado: `exacta`, `aproximada` (UTM redondeada al km o unos km fuera del
borde, p.ej. islas o costa) o `centroide` (la coordenada de la fuente cae
lejos de su comuna o no existe, y se usa el centro de la comuna). El script
imprime la lista de proyectos que quedaron en centroide para corregirlos en
el Excel.

`linea_tiempo` trae los hitos (postulación o entrega, aprobación, asignación
presupuestaria, inicio y término de ejecución) como `YYYY-MM`, igual que la
fuente, que registra las fechas a nivel de mes.

```json
{
  "Mejillones": [
    {
      "id": "MEJ 22_06 PLA",
      "codigo_fhl": "MEJ 22_06 PLA",
      "name": "Mejoramiento Plaza de Los Profesores",
      "tipo": "Espacios_Públicos",
      "subcategoria": "Plazas",
      "linea_trabajo": "Inversión Pública",
      "estado": "Cerrado",
      "estado_key": "cerrado",
      "monto": 0,
      "aportes_diseno": 7136000,
      "financiamiento": "PMU",
      "socio": "M_MEJ",
      "anio_convenio": 2022,
      "participantes": "S/I",
      "beneficiarios_hombres": "S/I",
      "beneficiarios_mujeres": "S/I",
      "magnitud": "S/I",
      "unidad": "S/I",
      "linea_tiempo": {
        "postulacion": "S/I",
        "aprobacion": "S/I",
        "asignacion_presupuestaria": "S/I",
        "inicio_ejecucion": "S/I",
        "termino_ejecucion": "S/I"
      },
      "region": "Antofagasta",
      "zona": "Norte",
      "convenio": "Vigente",
      "lat": -23.107936,
      "lng": -70.444231,
      "ubicacion_aproximada": false,
      "ubicacion_tipo": "exacta"
    }
  ]
}
```

## 🔧 Personalización

### Fotos de proyectos

Cada proyecto puede tener 3 fotos que se ven en un carrusel (link "📷 Ver
fotos" bajo el proyecto, en el sidebar y en el popup del mapa). Las imágenes
van en la carpeta `img/` (en la raíz del proyecto) y se asocian por `id` de
proyecto en `PROJECT_PHOTOS`, dentro de `assets/js/map.js`:

```js
const PROJECT_PHOTOS = {
    'MEJ 22_06 PLA': ['img/foto1.jpeg', 'img/foto2.jpeg', 'img/foto3.jpeg'] // Mejoramiento Plaza de Los Profesores
};
```

Ahora mismo solo está configurado para ese proyecto. Para agregar fotos a
otro, sube sus 3 imágenes a `img/` (con nombres que no choquen con las ya
existentes) y agrega una entrada nueva con su `id` (se puede ver en
`data/proyectos_comunas.json`). Un proyecto sin entrada en `PROJECT_PHOTOS`
simplemente no muestra el link de fotos.

### Agregar o actualizar proyectos

Actualizar el Excel `origen/Resumen_Proyectos_Huella_Local.xlsx` (hoja
PROYECTOS) y regenerar el JSON:

```
uv run --no-project --with pandas --with openpyxl --with pyproj --with shapely python scripts/transformar_proyectos.py
```

Mismo criterio de siempre: nada de datos inventados, `"S/I"` para lo que
falte. Se excluyen los proyectos con nombre "por definir", sin Código FHL o
de subcategorías que no van en el mapa (lista en `SUBCATEGORIAS_EXCLUIDAS`).
Los que no tienen "OK" en la columna JCF salen con `confirmado: false` y el
mapa muestra "Ubicación por confirmar".

### Revisión de ubicaciones (uso interno)

`revision/` es una página interna para completar la ubicación de los
proyectos por confirmar. Se despliega aparte, en **Render**, como sitio
estático (`render.yaml`); Vercel la excluye (`.vercelignore`) y solo publica
el mapa público.

1. Abrir la URL de Render y subir el Excel (hoja PROYECTOS, mismas columnas).
2. Elegir un proyecto en la lista o en el mapa, buscarlo en Google Maps
   (*Compartir* → *Copiar vínculo*) y pegar la URL.
3. **Descargar Excel**: es el mismo archivo con la columna `URL` completada
   (se crea al final si no existe).

El Excel se procesa solo en el navegador: no se sube a ningún servidor. Si
se cierra la pestaña sin descargar, se pierden las URL (la página avisa).

Para crearla en Render (una sola vez): *New* → *Blueprint* → elegir este
repo. Render lee `render.yaml`, crea el sitio `revision-huella-local` y lo
vuelve a desplegar solo cuando cambia `revision/` en `main`. En local:
servir la carpeta `revision/` con cualquier servidor estático.

### Cambiar estilos

Modifica `assets/css/style.css`:
- Colores principales: `#2c3e50`, `#3498db`
- Transiciones y animaciones
- Estilos responsivos

## 🔒 Seguridad

Es un sitio estático (sin servidor propio, sin login, sin base de datos), así
que no aplican captcha, límite de intentos de login, roles de admin ni Row
Level Security. Lo que sí está cubierto:

- **Content-Security-Policy** (meta en `index.html`): solo scripts propios y de
  unpkg, imágenes de los servidores de mapas, y conexiones solo a los datos
  propios y a Nominatim. Si se agrega un mapa base o librería de otro dominio,
  hay que sumarlo ahí o el navegador lo bloquea.
- **Subresource Integrity**: Leaflet y el buscador se cargan con hash
  `integrity`; si unpkg sirviera un archivo alterado, el navegador no lo ejecuta.
  Al subir de versión una librería hay que recalcular su hash.
- **Escape de HTML** (`esc()` en `map.js`): todo texto del Excel o de
  OpenStreetMap se escapa antes de mostrarse, para que no pueda inyectar código.
- **Buscador**: la consulta se limpia y acota (200 caracteres) y Nominatim se
  consulta como máximo 1 vez por segundo, según su política de uso.
- **Secretos**: el historial de git no tiene claves ni tokens. El Excel fuente
  (`origen/`) no se versiona.
- **CORS**: GitHub Pages responde siempre con `Access-Control-Allow-Origin: *`
  y no se puede cambiar; para cerrarlo habría que usar otro hosting (p.ej.
  Netlify/Cloudflare con cabeceras propias). Todo lo publicado es público de
  todas formas.
- **Datos publicados**: `data/proyectos_comunas.json` incluye *todos* los
  proyectos (también los tipos que la interfaz oculta) con montos y
  beneficiarios. Ocultar en la interfaz no es lo mismo que no publicar.

## 🛠️ Tecnologías

- **Leaflet.js**: Biblioteca de mapas interactivos
- **HTML5/CSS3**: Estructura y estilos
- **JavaScript Vanilla**: Sin dependencias externas
- **JSON**: Almacenamiento de datos geográficos

## 📄 Licencia

Desarrollado por [Dann LeBeau](https://dannlebeau.github.io/ownroute.github.io/)
(nombre de autor de Jose Cordova-Fredes). Los derechos patrimoniales sobre este
código están cedidos a la Fundación Huella Local, de forma específica para esta
obra. El autor conserva el reconocimiento de autoría (derecho moral, Ley
N° 17.336) y sus ideas, métodos y conocimientos.

El detalle de qué se cede y qué no está en [LICENSE](LICENSE); la autoría, en
[AUTHORS](AUTHORS). Hay que mantener los avisos de autoría del código y el
crédito "Desarrollado por Dann LeBeau" en los sitios publicados.
