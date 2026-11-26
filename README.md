# Daylory · legales y soporte

Sitio estático público de Daylory para la política de privacidad, los términos de uso y soporte.

- Producción: <https://miguelangelxramirez.github.io/daylory-legal/>
- Privacidad: <https://miguelangelxramirez.github.io/daylory-legal/privacidad/>
- Términos: <https://miguelangelxramirez.github.io/daylory-legal/terminos/>
- Soporte: <https://miguelangelxramirez.github.io/daylory-legal/soporte/>

## Idiomas

Las páginas legales están en español (raíz, URLs históricas: `privacidad/`, `terminos/`, `soporte/`) y en
`en/`, `fr/`, `de/`, `it/` y `pt-br/`, con los mismos slugs en inglés (`privacy/`, `terms/`, `support/`).
La app elige la URL por su idioma (`AppLanguage.identifier` → `CaloryDay/Core/Subscription/LegalLinks.swift`)
con fallback a inglés. Cada página declara `lang`, `hreflang` alternos y un selector de idioma en el pie.
La versión inglesa sirve a en-US y en-GB. Al cambiar un texto legal, cambia todas las versiones.

No contiene código de la app, credenciales, analytics ni dependencias de terceros. GitHub Pages
publica directamente la rama `main` desde la raíz.

Copyright © 2026 Miguel Ángel Ramírez. Todos los derechos reservados sobre el contenido, salvo las
marcas, servicios y materiales de terceros enlazados en sus respectivas condiciones.
