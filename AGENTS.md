# AGENTS.md

Guía para agentes de IA (Claude Code, Copilot, Cursor, etc.) que trabajen en este repositorio.

## Proyecto
**Protein App**: app para registrar comidas y calcular calorías, proteína, carbohidratos y grasas, con búsqueda, código de barras, historial y (Fase 3) reconocimiento por foto. Plan general en [PLAN.md](PLAN.md).

- **Formato principal: PWA** (web instalable en Android, iOS y escritorio). Es lo que se construye y se prueba primero.
- **App móvil nativa (Expo):** se conserva para publicarla más adelante en Play Store y App Store. No se elimina ni se deja romper.
- **Backend:** Supabase (Auth, Postgres con RLS, Storage, Edge Functions), compartido por la PWA y la app móvil.
- **Idioma:** la interfaz, las specs y la documentación van en español; el código (identificadores) en inglés.

## Estado de la migración a PWA (Spec 006)
La migración se define en [`specs/006-pwa-plataforma/`](specs/006-pwa-plataforma/) y avanza por tareas aprobadas.
- **Hasta completar la tarea de reestructuración**, la app Expo sigue en la raíz del repositorio (`src/`, `app.json`) y valen los comandos de la sección "Comandos actuales".
- **Después**, rige la estructura de monorepo de la sección "Arquitectura". Al terminar cada tarea de la Spec 006, actualiza este archivo si cambió algo.

## Flujo de trabajo: Spec-Driven Development (SDD)
Todo cambio funcional parte de una spec en `specs/NNN-nombre/`, en este orden:

| Paso | Archivo | Contenido | Puerta |
|---|---|---|---|
| 1 | `requirements.md` | Historias de usuario y criterios de aceptación en formato **EARS** (`CUANDO… EL SISTEMA DEBERÁ…`) | Aprobación del usuario |
| 2 | `design.md` | Arquitectura, modelo de datos, rutas, componentes, errores y estrategia de pruebas | Aprobación del usuario |
| 3 | `tasks.md` | Checklist de tareas pequeñas, cada una ligada a requisitos (`R1.2`) | Aprobación del usuario |
| 4 | Implementación | Una tarea a la vez, marcándola `[x]` en `tasks.md` al terminar | Revisión de código, chequeo de tipos y tests en verde |

Reglas:
- **No escribir código de producción sin spec aprobada.** Correcciones menores (typos, lint, formato) no requieren spec.
- Si durante la implementación cambia algo del diseño, **actualiza primero la spec** y luego el código.
- Cada requisito debe quedar cubierto por al menos un test o una verificación manual descrita en `tasks.md`.
- Estado de una spec: encabezado `Estado: Borrador | Aprobado | Implementado`.

## Arquitectura (objetivo de la Spec 006)
Monorepo con **pnpm workspaces + Turborepo**:
```
apps/
  web/            # PWA: Vite + React + TypeScript (formato principal)
  mobile/         # App Expo (React Native) para las tiendas; se mantiene compilando
packages/
  core/           # lógica de dominio SIN UI: tipos, cálculos (macros, metas, fechas), validaciones Zod,
                  # acceso a Supabase y Open Food Facts. La usan web y mobile.
  ui/             # componentes web estandarizados (shadcn/ui + Tailwind) con sus historias de Storybook
  config/         # configuración compartida: tsconfig, ESLint, Prettier, Tailwind
supabase/
  migrations/     # SQL versionado; nunca editar una migración ya aplicada, crear otra
  functions/      # Edge Functions (secretos y llamadas a IA)
tests/            # tests SQL y E2E (Playwright)
specs/            # especificaciones SDD
prototypes/       # experimentos aislados (paquete propio, sin spec); ninguna app los importa
```
Reglas de dependencias:
- `apps/*` pueden importar `packages/*`; **`packages/*` nunca importan `apps/*`**.
- `packages/core` no importa React, React Native ni nada del navegador: solo TypeScript, Zod y el cliente de Supabase.
- La lógica de negocio va en `packages/core`; las apps solo tienen pantallas, navegación y componentes.

## Stack
| Área | Web (PWA) | Móvil | Compartido |
|---|---|---|---|
| Lenguaje | TypeScript estricto | TypeScript estricto | TypeScript estricto |
| Framework | React + **Vite** | React Native + **Expo** (SDK 57) | — |
| Rutas | **TanStack Router** | Expo Router | — |
| Datos | **TanStack Query** | TanStack Query | consultas en `packages/core` |
| Estilos y componentes | **Tailwind CSS + shadcn/ui** (Radix) en `packages/ui` | `StyleSheet` + tokens | tokens de diseño |
| Formularios | **React Hook Form + Zod** | estado local + Zod | esquemas Zod en `packages/core` |
| PWA | **vite-plugin-pwa** (Workbox) | — | — |
| Código de barras | `BarcodeDetector` + respaldo **zxing-wasm** | expo-camera | validación GTIN en `packages/core` |
| Gráficos | Recharts o SVG propio | react-native-svg | cálculos en `packages/core` |
| Tests | **Vitest** + Testing Library, **Playwright** (E2E) | Jest (jest-expo) | Vitest; tests SQL en Postgres 16 |
| Catálogo de componentes | **Storybook** | — | — |
| Backend | Supabase | Supabase | migraciones y Edge Functions |
| Calidad | ESLint + **Prettier**, lefthook (pre-commit), CI en GitHub Actions | | |

Las decisiones abiertas (hosting, librería de gráficos, alcance sin conexión) se cierran en la Spec 006.

## Convenciones
- Funciones de cálculo (macros, metas, fechas) **puras** y con tests junto al archivo (`*.test.ts`).
- **Componentes web:** se crean y modifican solo en `packages/ui`, con variantes (no estilos sueltos por pantalla), una historia de Storybook y accesibles (rol, etiqueta, foco visible, contraste AA, área táctil ≥ 44 px).
- **Estilos:** solo con las clases de Tailwind y los tokens del tema (colores, espacios, radios); sin colores en duro.
- **Formularios:** React Hook Form con un esquema Zod de `packages/core`; los mismos límites en web, móvil y base de datos.
- **Fechas:** día local del usuario (`YYYY-MM-DD`), con las utilidades de `packages/core`.
- Commits pequeños en inglés, en modo imperativo (`Add food search screen`).

## Seguridad (obligatorio)
- Toda tabla nueva en Supabase lleva **RLS** activado, políticas por `auth.uid()` y un **test SQL** que pruebe que un usuario no ve ni cambia datos de otro.
- **Secretos** (claves de IA, USDA, cuentas de servicio) **solo** en Edge Functions o en los secretos de CI. En las apps solo variables públicas (`VITE_*`, `EXPO_PUBLIC_*`), validadas con Zod al arrancar.
- **Nunca** usar la clave `service_role` / `secret` de Supabase en código de cliente.
- Validar con Zod **toda** entrada del usuario y toda respuesta externa (Open Food Facts, IA) antes de usarla.
- Web: cabeceras de seguridad en el hosting (CSP sin `unsafe-inline` para scripts, HSTS, `X-Content-Type-Options`, `Referrer-Policy`, `frame-ancestors 'none'`). No usar `dangerouslySetInnerHTML`.
- Auth: Supabase Auth con flujo **PKCE** y URLs de redirección permitidas solo para los dominios propios.
- Edge Functions: verificar el JWT del usuario y aplicar límites de uso.
- Dependencias: instalar solo paquetes mantenidos y populares; no agregar dependencias para lo que se resuelve en pocas líneas. CI corre auditoría de dependencias y escaneo de secretos.
- No registrar (logs) datos personales ni de salud.

## No confíes en tu entrenamiento
Expo, Vite, Tailwind, TanStack y Supabase cambian seguido. Antes de usar una API:
1. Revisa la versión instalada en el `package.json` del paquete correspondiente.
2. Consulta la documentación de esa versión (Expo: `https://docs.expo.dev/versions/v<major>.0.0/` e índice `https://docs.expo.dev/llms.txt`).
3. Si no hay red, revisa los tipos en `node_modules/<paquete>`; para Expo, `node_modules/expo/bundledNativeModules.json`.

## Comandos actuales (antes de la reestructuración)
```bash
npx expo install <paquete>  # SIEMPRE en vez de npm install para la app Expo
npm start                   # servidor de desarrollo (Expo Go)
npm run lint                # ESLint
npm run typecheck           # tsc --noEmit
npm test                    # Jest
npm run test:db             # migraciones + tests SQL (requiere DATABASE_URL)
```

## Comandos objetivo (monorepo)
```bash
pnpm install                       # dependencias de todo el monorepo
pnpm dev --filter web              # PWA en desarrollo
pnpm dev --filter mobile           # app Expo
pnpm lint && pnpm typecheck && pnpm test   # en todos los paquetes (Turborepo)
pnpm test:e2e                      # Playwright sobre la PWA
pnpm test:db                       # tests SQL
pnpm storybook                     # catálogo de componentes
```
**Antes de dar una tarea por terminada:** lint, typecheck y tests en verde (y `test:db` si toca SQL, `test:e2e` si toca pantallas web).

## App móvil (Expo)
- Solo **Expo Router**. `(auth)` = pantallas sin sesión; `(app)` = con sesión (`Stack.Protected`).
- No existen `ios/` ni `android/` (Continuous Native Generation): configura en `app.json` y config plugins.
- Expo Go solo incluye sus módulos nativos; una librería con código nativo exige un development build (`npx eas-cli@latest build --profile development`).

## PWA
- Debe poder **instalarse** (manifest con íconos y nombre), cargar el **shell sin conexión** y avisar cuando haya una versión nueva.
- Cámara y código de barras con APIs del navegador; siempre con alternativa de ingreso manual.
- Probar en Chrome Android y Safari iOS (comportamiento de PWA instalada distinto al de pestaña).
