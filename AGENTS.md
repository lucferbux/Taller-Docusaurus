# AGENTS.md · Taller-Docusaurus

Guía para agentes de código. `CLAUDE.md` solo importa este fichero: edita este.

## Qué es

La documentación del Taller Proyecto Web, publicada en https://taller-threepoints-docs.netlify.app.

## Estructura

- `docs/`: una carpeta por sesión
- `blog/`: artículos de apoyo
- `src/`, `static/`: páginas propias y recursos

## Comandos

```bash
npm ci
npm run dev
npm run build
```

## Reglas

- Es material docente: prima que se entienda. No refactorices ni cambies de librería sin que se pida.
- Dependencias: usa `npm ci` y sube siempre el `package-lock.json`. Dependabot agrupa las actualizaciones menores y las de seguridad; las mayores se revisan a mano.
- Antes de dar algo por hecho, ejecuta `lint` y `build` donde existan.
