# Honrado Forestal — Web

Web multipágina estática para Honrado Forestal (servicios forestales en Cáceres).

## Estructura

```
honrado-forestal/
├── index.html           # Página principal
├── nosotros.html        # Quiénes somos
├── servicios.html       # Catálogo de servicios
├── contacto.html        # Contacto + FAQ
└── assets/
    ├── css/             # Estilos
    ├── js/              # Layout compartido (nav + footer)
    └── images/          # Fotos del cliente
```

## Despliegue en Vercel

1. Subir esta carpeta a un repo de GitHub (o subirla directamente desde Vercel CLI).
2. En Vercel: **New Project → Import → Other (Static)**.
3. Framework Preset: **Other**. Build command: vacío. Output directory: `./`.
4. Deploy. Vercel te da una URL `*.vercel.app` lista para enseñar al cliente.

### Vercel CLI (alternativa rápida)

```bash
cd honrado-forestal
npx vercel
# Seguir el wizard. Project name: honrado-forestal. Framework: Other.
```

## Tras la venta

- Comprar dominio en IONOS (sugerencia: `honradoforestal.es`).
- Apuntar el dominio a Vercel (DNS A record o CNAME según indique Vercel).
- Transferir ownership del proyecto al cliente solo tras cobro completo.

## Datos del negocio (centralizados en JS)

Si cambia el teléfono o email, editar **una sola vez** en `assets/js/layout.js`:

```js
const PHONE = '635090207';
const EMAIL = 'honrado.forestal@gmail.com';
```

Y luego revisar también `index.html` (CTA del hero), `servicios.html` y `contacto.html` (números hardcodeados en mensajes WhatsApp pre-rellenados).

## CTAs

Todos los WhatsApp llevan un mensaje pre-rellenado distinto según contexto:
- Hero / footer: presupuesto general
- Cada servicio: mensaje con el servicio específico
- Urgencias: llamada telefónica directa

## Notas de diseño

- Paleta: verde bosque profundo (#1f3a25) + ámbar tierra (#c8881e)
- Tipografías: Fraunces (display, serif) + Inter (body)
- Diseño inspirado en Marle Forestal pero modernizado y centrado en conversión local
