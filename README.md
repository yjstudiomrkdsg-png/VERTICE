# VÉRTICE — Catálogo de Franelas (GitHub Pages)

Catálogo web oficial de **VÉRTICE** con carrito de compras, cálculo automático en bolívares a **tasa oficial BCV del día** y envío de pedidos directo al WhatsApp (`04248188581`).

## Estructura lista para GitHub Pages

```text
.
├── .gitignore        # Ignora archivos basura del sistema
├── .nojekyll         # Acelera el despliegue en GitHub Pages
├── index.html        # Catálogo público para tus clientes
├── styles.css        # Estilos VÉRTICE (negro + azul cobalto #1700AC)
├── app.js            # Carrito, filtros, tasa BCV en vivo y WhatsApp
├── config.js         # Datos de la tienda (WhatsApp, BCV, ubicación)
├── productos.js      # Las 12 franelas cargadas
├── admin.html        # Panel visual para cambiar precios o sumar diseños
├── admin.css         # Estilos del panel
├── admin.js          # Exportación de productos.js y config.js
├── README.md         # Esta guía
└── img/              # Logo y fotos optimizadas (sin espacios ni tildes)
    ├── logo.png
    ├── bad-bunny-baile-inolvidable.jpg
    ├── bad-bunny-yonaguni.jpg
    ├── bts-arirang.jpg
    ├── bts-bulletproof.jpg
    ├── canserbero-all-we-need.jpg
    ├── canserbero-tirone-collage.jpg
    ├── daddy-yankee-big-boss.jpg
    ├── danny-ocean-el-mundo.jpg
    ├── danny-ocean-retrato.jpg
    ├── elena-rose-caracas-2000.jpg
    ├── elena-rose-fenomenal.jpg
    └── karol-g-tropicoqueta.jpg
```

## Cómo subirlo a GitHub y activarlo gratis

1. Entra a [github.com](https://github.com) y pulsa **New repository**.
2. Nómbralo por ejemplo **`vertice-catalogo`**, déjalo en **Public** y pulsa **Create repository**.
3. Pulsa **Add file → Upload files**.
4. Arrastra **todo el contenido** de esta carpeta (incluyendo la carpeta `img/` y el archivo `.nojekyll`), escribe un mensaje (ej. `Subir catálogo VÉRTICE`) y pulsa **Commit changes**.
5. Ve a **Settings → Pages**.
6. En **Build and deployment → Source**, deja **Deploy from a branch**.
7. En **Branch**, elige **`main`** y carpeta **`/ (root)`**, luego pulsa **Save**.
8. Espera ~1 minuto y recarga la página: arriba aparecerá tu enlace público:
   `https://TU-USUARIO.github.io/vertice-catalogo/`

## Notas rápidas

- **Precios:** las 12 franelas tienen `$15.00` como referencia; cámbialos cuando quieras desde `admin.html` o en `productos.js`.
- **Instagram:** agrega tu usuario y enlace real en `config.js` (`instagram` e `instagramUrl`) para que aparezca en el pie de página.
- **Tasa BCV:** se actualiza automáticamente al abrir el catálogo (`ve.dolarapi.com` / `rates.dolarvzla.com`). Si no hay conexión, usa la tasa guardada en caché o `tasaBs` en `config.js`.
- **Pedidos:** llegan directo a tu WhatsApp (`+58 424 818 8581`) sin métodos de pago en el formulario.
- **Ocultar enlace al panel:** si no quieres que aparezca el enlace `Panel de productos` en el pie de página público, borra la línea `<li><a href="admin.html">Panel de productos</a></li>` en `index.html`.
