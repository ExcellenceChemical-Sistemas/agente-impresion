<div align="center">

<img src="docs/img/logo.png" alt="Excellence Chemical" width="320" />

# Agente de impresión de etiquetas

**Servicio para Windows que dibuja e imprime las etiquetas del Sistema de Gestión Excellence Chemical** en una
impresora Epson TM-C3500.

![Node](https://img.shields.io/badge/Node.js-20+-339933?logo=nodedotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Puppeteer](https://img.shields.io/badge/Puppeteer-Chrome_headless-40B5A4?logo=puppeteer&logoColor=white)
![Handlebars](https://img.shields.io/badge/Plantillas-Handlebars-f0772b?logo=handlebarsdotjs&logoColor=white)
![Windows](https://img.shields.io/badge/Windows-PowerShell-0078D6?logo=windows&logoColor=white)

<img src="docs/img/etiqueta-con-rombo.png" alt="Etiqueta con rombo NFPA" width="70%" />

</div>

---

## Contenido

- [Qué hace](#qué-hace)
- [Galería de plantillas](#galería-de-plantillas)
- [Cómo funciona](#cómo-funciona)
- [Requisitos](#requisitos)
- [Instalación](#instalación)
- [Configuración](#configuración)
- [Uso](#uso)
- [Actualizar el agente en la PC](#actualizar-el-agente-en-la-pc)
- [Agregar una plantilla nueva](#agregar-una-plantilla-nueva)
- [Solución de problemas](#solución-de-problemas)
- [Repositorios relacionados](#repositorios-relacionados)

## Qué hace

- **Imprime** las etiquetas que se generan desde el sistema web, con los datos del lote, el rombo NFPA 704 y un
  código QR verificable.
- **Dibuja las vistas previas** que se ven en el sistema antes de imprimir, sin mandar nada a la impresora.
- **Informa el estado de la impresora** (sin papel, sin tinta, tapa abierta, atasco) para que el sistema avise
  y deje los trabajos en espera.
- **Arranca solo** con Windows y se reinicia si se cae, sin abrir dos agentes a la vez.

## Galería de plantillas

> Datos de ejemplo. Las plantillas están en [`assets/templates/`](assets/templates).

| Estándar 10×6 (`estandar.hbs`) | Estándar navideña 10×6 (`estandar-navidad.hbs`) |
|:---:|:---:|
| <img src="docs/img/etiqueta-estandar.png" alt="Estándar" /> | <img src="docs/img/etiqueta-estandar-navidad.png" alt="Estándar navideña" /> |
| **Con rombo NFPA 10×6 (`con-rombo.hbs`)** | **Completa con rombo 10×8.5 (`completa-rombo-85.hbs`)** |
| <img src="docs/img/etiqueta-con-rombo.png" alt="Con rombo" /> | <img src="docs/img/etiqueta-completa-rombo-85.png" alt="Completa con rombo" /> |
| **Rótulo 20×10 (`completa-rombo-20x10.hbs`)** | |
| <img src="docs/img/etiqueta-rotulo-20x10.png" alt="Rótulo 20x10" /> | |

**Formatos disponibles:**

| Papel | Plantillas |
|---|---|
| 10 × 6 cm | `estandar`, `estandar-navidad`, `estandar-clasico-60`, `estandar-sinqr`, `con-rombo`, `con-rombo-sinqr`, `completa-rombo`, `blanco` |
| 10 × 8.5 cm | `estandar-85`, `estandar-sinqr-85`, `con-rombo-85`, `con-rombo-sinqr-85`, `completa-rombo-85` |
| 20 × 10 cm | `completa-rombo-20x10`, `estandar-sinqr-20x10`. Se imprimen giradas 90°, porque la Epson acepta 108 mm de ancho. |
| 10 × 2.5 cm | `muestras` |

## Cómo funciona

<p align="center">
  <img src="docs/img/arquitectura.png" alt="Arquitectura del sistema" width="100%" />
</p>

1. **Consulta** cada 3 s los trabajos pendientes (`GET /etiquetas/trabajos/pendientes`), autenticado con el
   header `x-agent-token`.
2. **Renderiza** cada trabajo con su plantilla Handlebars y la convierte en PNG a 360 dpi con Puppeteer
   (Chrome headless).
3. **Imprime** la imagen con `scripts/imprimir-etiqueta.ps1`, que usa GDI+ con el tamaño de papel del formato.
4. **Reporta** el resultado (`PATCH /etiquetas/trabajos/:id/estado`) como `IMPRESO` o `ERROR`.

En paralelo:

- **Estado de la impresora** cada ~15 s (`POST /etiquetas/agente/estado`, leído con `scripts/estado-impresora.ps1`).
  Si hay un problema que bloquea, los trabajos quedan en espera en vez de fallar.
  Windows no informa **qué color** de tinta falta: eso se ve en el monitor de Epson.
- **Vistas previas** (`GET /etiquetas/vista-previa/pendientes`): dibuja la etiqueta y devuelve la imagen
  (`POST /etiquetas/vista-previa/:id/imagen`) sin imprimirla.

La etiqueta impresa no incluye pictogramas GHS ni número de envase: esa información se ve al escanear el QR.

## Requisitos

- Windows con la Epson TM-C3500 instalada, con los tamaños de papel personalizados que usan las plantillas
  (por ejemplo `Mate Brilloso 10x6 cm`).
- Node.js 20 o superior.
- Conexión a internet. Puppeteer descarga su propio Chrome al instalar.

## Instalación

```bash
npm install
cp .env.example .env    # completar los valores
npm run build
```

## Configuración

| Variable | Requerida | Descripción | Valor por defecto |
|---|:---:|---|---|
| `BACKEND_URL` | ✅ | API del sistema vía el proxy del frontend: `https://<dominio-del-frontend>/api`. Debe usar `https://` (salvo `localhost`). | — |
| `AGENT_TOKEN` | ✅ | Mismo valor que `AGENT_TOKEN` en el backend. | — |
| `EPSON_PRINTER_NAME` | — | Nombre exacto de la impresora en Windows. | `EPSON TM-C3500 Ver2` |
| `EPSON_PAPER_SIZE` | — | Papel de 10 × 8.5 cm. | `Mate Brilloso 10x8.5 cm` |
| `EPSON_PAPER_SIZE_BLANCO` | — | Papel de 10 × 6 cm. | `Mate Brilloso 10x6 cm` |
| `EPSON_PAPER_SIZE_MUESTRAS` | — | Papel de 10 × 2.5 cm. | `Mate Brilloso 10x2.5 cm` |
| `EPSON_PAPER_SIZE_20X10` | — | Papel del rótulo de 20 × 10 cm. | `Mate Brilloso 20x10 cm` |
| `EPSON_ROTAR_20X10` | — | Giro del rótulo de 20 × 10: `90` o `-90`. | `90` |
| `POLL_INTERVAL_MS` | — | Intervalo de consulta, en milisegundos. | `3000` |

El `.env` contiene el token y **no se sube al repositorio**.

## Uso

| Comando | Descripción |
|---|---|
| `npm run start` | Ejecuta la versión compilada (`dist/`). Es la forma normal en la PC. |
| `npm run dev` | Ejecuta desde el código fuente con `tsx`. |
| `npm run build` | Compila TypeScript a `dist/`. |

**Verificación al arrancar.** Antes de imprimir, el agente comprueba que `BACKEND_URL` responde (`GET /salud`) y
que el token es aceptado. Si algo falla, lo explica en la consola y reintenta cada 10 s.

**Arranque automático.** Para que arranque al iniciar sesión y se reinicie si se cae:

```powershell
powershell -ExecutionPolicy Bypass -File scripts\instalar-inicio-automatico.ps1
```

- Crea la tarea programada `AgenteImpresionExcellence`. No pide permisos de administrador; con `-Quitar` se elimina.
- El lanzador `scripts/ejecutar-agente.ps1`:
  - guarda la salida en `logs/agente.log`, que se rota a los 5 MB;
  - nunca abre un segundo agente.
- Es una tarea y no un servicio a propósito: un servicio de Windows no ve las impresoras del usuario.
  Por eso la PC debe tener la sesión iniciada. Conviene activar el inicio de sesión automático.

## Actualizar el agente en la PC

1. Cerrá el agente con `Ctrl + C` en su ventana.
2. Descargá el ZIP de la rama `master` y reemplazá la carpeta. **Conservá tu `.env`.**
3. Ejecutá `npm install` (solo si cambiaron dependencias), `npm run build` y `npm run start`.

## Agregar una plantilla nueva

1. Creá el `.hbs` en `assets/templates/`, partiendo de una existente. Usá solo `px`: las unidades físicas
   (`mm`, `pt`) se calculan a 96 dpi y salen 3,75 veces más chicas.
2. Registrá su formato en `FORMATOS` (`src/etiqueta-generator.ts`) con alto y papel. Si no está registrada,
   usa 10 × 8.5 cm por defecto.
3. Si usa una imagen de fondo, sumala al mapa `FONDOS`.
4. Probá el render: `npx tsx scripts/test-render.ts` guarda los PNG en `scripts/out/`.
5. Después del merge y de actualizar la PC, creá la plantilla en el sistema
   (**Plantillas → Nueva plantilla**) con el nombre del archivo `.hbs`.

Dejá los adornos dentro del marco, porque la impresora corta el borde superior y el derecho.

## Solución de problemas

| Síntoma | Qué revisar |
|---|---|
| "BACKEND_URL debe usar https://" | Usá la URL `https://…/api` del frontend. |
| El agente dice que el token no es válido | `AGENT_TOKEN` debe ser igual en el `.env` y en el backend. |
| "No se encontró el tamaño de papel …" | El mensaje lista los papeles disponibles: el nombre del `.env` debe coincidir exactamente con el del driver. |
| El rótulo 20×10 sale de cabeza | Cambiá `EPSON_ROTAR_20X10` a `-90`. |
| Los trabajos quedan "en espera" | La impresora informa un problema (papel, tinta, tapa): revisá el monitor de Epson. |

## Repositorios relacionados

| Repositorio | Descripción |
|---|---|
| [Sistema-de-Etiquetado-v2-Backend](https://github.com/ExcellenceChemical-Sistemas/Sistema-de-Etiquetado-v2-Backend) | API que encola los trabajos de impresión. |
| [Sistema-de-Etiquetado-v2-Frontend](https://github.com/ExcellenceChemical-Sistemas/Sistema-de-Etiquetado-v2-Frontend) | Aplicación web donde se generan las etiquetas. |

---

<div align="center">
<sub>© Excellence Chemical S.A.C. — Uso interno.</sub>
</div>
