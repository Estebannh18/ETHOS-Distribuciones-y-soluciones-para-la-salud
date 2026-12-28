<div align="center">

# Ethos

**Sitio web y catálogo de una distribuidora farmacéutica en Bucaramanga**

![Next.js](https://img.shields.io/badge/Next.js-16-000?style=flat-square&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-19-087EA4?style=flat-square&logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-0891B2?style=flat-square&logo=tailwindcss&logoColor=white)

<img src="docs/capturas/inicio.png" alt="Página de inicio de Ethos" width="90%">

</div>

El cliente busca entre más de 8.000 productos, arma su cotización y la envía por WhatsApp a un asesor. No hay backend ni precios públicos.

## Funciones

| Función | Descripción |
|---|---|
| **Catálogo** | 8.140 referencias de 549 laboratorios, con búsqueda por principio activo, marca, laboratorio o código |
| **Filtros** | Línea de producto, laboratorio, letra inicial y cadena de frío |
| **Cotización** | Lista de productos que se envía como mensaje de WhatsApp |
| **Páginas** | Inicio, nosotros, catálogo, contacto y textos legales |

<div align="center">
<img src="docs/capturas/catalogo.png" alt="Catálogo de productos con filtros" width="90%">
</div>

## Inicio rápido

```bash
npm install
npm run dev
```

Abre <http://localhost:3000>. Para compilar la versión de producción usa `npm run build`.

## Actualizar el catálogo

El catálogo se genera desde el Excel interno (hojas `CATALOGO_1` y `PRODUCTOS`), que no se sube al repositorio:

```bash
node scripts/build-catalog.mjs "<ruta>/ListasdePreciosYCosto_DEFINITIVO.xlsx"
```

El script **descarta** precios, IVA, CUM, INVIMA, ATC, NIT, disponibilidad y códigos de proveedor. Solo publica código Ethos, descripción, laboratorio, línea, vía y cadena de frío.

Los nombres de laboratorio se formatean automáticamente. Las excepciones y variantes que se unifican están en `LAB_OVERRIDE`, dentro del script.

## Seguridad

- Encabezados de seguridad (CSP, HSTS, X-Frame-Options y otros) en `next.config.ts`.
- Sin variables secretas: el formulario solo arma un mensaje de WhatsApp. No subas archivos `.env*` ni los Excel con precios.
- Revisa `npm audit` antes de cada publicación.

## Pendientes

- [ ] Confirmar correo y horario en `src/lib/site.ts`
- [ ] Revisión legal de `src/app/legal/[doc]/page.tsx`
