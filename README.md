# Catálogo Papelería La Bendición

Catálogo web de **Papelería La Bendición**, en Bávaro, República Dominicana. Muestra los productos de la tienda por categoría, con fotos y precios, y un apartado de diseños y videos de sublimación (tazas, termos y botellas personalizadas).

- WhatsApp: [849-884-5005](https://wa.me/18498845005)
- Dirección: Calle Fidel Martínez, luego del Atlético Punta Cana, Bávaro

## Qué incluye

- **Catálogo por pestañas:** Escolar, Libretas, Estuches y loncheras, Oficina, Manualidades, Regalos y fiesta y Sublimación (72 productos).
- **Buscador** por nombre de producto, que funciona aunque no se escriban los acentos.
- **Pedido por WhatsApp:** cada producto tiene un botón que abre WhatsApp con el mensaje ya escrito.
- **Diseños y videos:** galería con filtros (Con diseño, Tazas, Termos y Botellas). Al tocar una tarjeta se abre el diseño junto a su video, con botones para ir al anterior o al siguiente.
- **Se adapta a todas las pantallas:** celular, tablet y computadora, con modo oscuro automático.

## Estructura

```
.
├── index.html   # Todo el sitio en un solo archivo (HTML, CSS, JS, fotos y videos)
└── README.md
```

No necesita instalación, dependencias ni proceso de compilación. Lo único externo son las tipografías de Google Fonts (Lora y Poppins); si no cargan, se usan tipografías del sistema.

## Cómo verlo en tu computadora

Descarga `index.html` y ábrelo con cualquier navegador.

## Cómo publicarlo

### Netlify
1. Entra a [app.netlify.com/drop](https://app.netlify.com/drop).
2. Arrastra la carpeta que contiene `index.html`.

### GitHub Pages
1. Ve a **Settings → Pages**.
2. En *Source* elige la rama `main` y la carpeta `/ (root)`.
3. Guarda. El sitio queda en `https://TU-USUARIO.github.io/NOMBRE-DEL-REPOSITORIO/`.

## Cómo actualizar precios o productos

Los productos están en `index.html`, dentro de un bloque de texto con una línea por producto, con este formato:

```
categoría|nombre|precio|desde
```

- `categoría`: `e` Escolar, `l` Libretas, `s` Estuches y loncheras, `o` Oficina, `m` Manualidades, `r` Regalos y fiesta, `u` Sublimación.
- `precio`: número en RD$. Si se deja vacío, el producto muestra "Consultar precio".
- `desde`: poner `1` si el precio es "desde".

Ejemplo:

```
e|Lapicero azul|20
m|Pega blanca|30|1
e|Estuche de geometría con compás|
```

El orden de las líneas debe coincidir con el orden de las fotos del catálogo. Para agregar productos nuevos con foto, lo más fácil es pedir la actualización completa del archivo.

## Notas

- Los precios están en pesos dominicanos (RD$) y pueden cambiar.
- Los videos y diseños están incluidos dentro de `index.html`, por eso el archivo pesa unos 15 MB. Para añadir muchos más videos conviene guardarlos como archivos aparte en una carpeta `videos/`.
- Los diseños de clientes que aparecen en la galería deben publicarse solo con permiso de cada cliente.

## Licencia

Contenido y marca © Papelería La Bendición. Todos los derechos reservados.
