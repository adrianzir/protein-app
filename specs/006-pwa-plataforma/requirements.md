# Spec 006 · PWA y plataforma — Requisitos

**Estado:** Borrador
**Fase del plan:** transversal (cambia el formato principal a PWA; ver [PLAN.md](../../PLAN.md))
**Reemplaza parcialmente:** el formato de entrega de las Specs 001, 002 y 004 (las funciones no cambian)
**Plataformas:** PWA en Chrome/Edge (Android y escritorio) y Safari (iOS/iPadOS 16.4 o superior); la app Expo se mantiene

## Contexto
La app se construyó como app móvil con Expo. Para construir y probar más rápido, el formato principal pasa a ser una **PWA**: se abre con un enlace, se instala en la pantalla de inicio y se actualiza sin pasar por las tiendas. La app Expo **se conserva** para publicarla más adelante en Play Store y App Store.

Para que ambas convivan sin duplicar lógica, el repositorio pasa a ser un **monorepo** con la lógica de dominio compartida. Se aprovecha el cambio para **estandarizar los componentes**, **reforzar la seguridad** y **automatizar la calidad y el despliegue**.

## Alcance
**Incluye:** monorepo con lógica compartida; PWA con las mismas funciones que hoy tiene la app (Specs 001, 002 y 004); instalación y funcionamiento básico sin conexión; sistema de componentes estandarizado; medidas de seguridad; tests, CI y despliegue automático con vistas previas.

**No incluye:** la foto con IA (Spec 003, se implementa después sobre la PWA); anuncios y Premium (Spec 005); registrar comidas sin conexión (se evalúa después); notificaciones push; publicar en tiendas; cambios en las funciones existentes salvo los que exija la web.

## Glosario
- **PWA:** aplicación web que se puede instalar y que funciona en parte sin conexión gracias a un *service worker*.
- **Shell:** la parte fija de la app (código, estilos, íconos) que permite abrirla sin conexión.
- **Monorepo:** un solo repositorio con varias apps y paquetes compartidos.
- **Vista previa:** una copia desplegada de la PWA para revisar un PR antes de fusionarlo.

---

## R1 · Monorepo y lógica compartida
1. El repositorio DEBERÁ organizarse en `apps/web` (PWA), `apps/mobile` (Expo) y paquetes compartidos, con un solo comando para instalar, revisar y probar todo.
2. Los tipos, cálculos (macros, metas, fechas), validaciones y el acceso a Supabase y Open Food Facts DEBERÁN vivir en un paquete compartido sin dependencias de interfaz, usado por la web y por la app móvil.
3. La app Expo DEBERÁ seguir compilando y pasando sus tests después de la reestructuración, sin perder funciones.
4. El historial de Git DEBERÁ conservarse (mover archivos, no copiarlos).

## R2 · Paridad de funciones en la PWA
**Historia:** Como usuario, quiero usar desde el navegador todo lo que hoy hace la app.

1. La PWA DEBERÁ ofrecer las funciones de las Specs 001, 002 y 004: cuenta, perfil y metas, búsqueda, alimentos propios, registro y edición, Hoy con navegación por días, código de barras (cámara e ingreso manual), recientes, favoritos, repetir de ayer y Progreso.
2. Los cálculos y validaciones DEBERÁN dar exactamente los mismos resultados que en la app móvil (mismo código compartido).
3. CUANDO el navegador no permita la cámara o no tenga lector de códigos, EL SISTEMA DEBERÁ ofrecer el ingreso manual del código.
4. La PWA DEBERÁ usar la misma base de datos y cuentas que la app móvil: una cuenta creada en una funciona en la otra.

## R3 · Instalación y uso sin conexión
1. La PWA DEBERÁ poder instalarse en Android, iOS y escritorio, con nombre, íconos y pantalla de inicio propios.
2. CUANDO no haya conexión, EL SISTEMA DEBERÁ abrir el shell y mostrar un aviso claro de "Sin conexión"; los datos ya vistos de Hoy DEBERÁN poder consultarse si están en caché.
3. MIENTRAS no haya conexión, las acciones que guardan datos DEBERÁN desactivarse con una explicación, sin perder lo que el usuario escribió.
4. CUANDO haya una versión nueva, EL SISTEMA DEBERÁ avisarlo y permitir actualizar con un toque.
5. La PWA DEBERÁ cumplir los criterios de instalabilidad de los navegadores y obtener en Lighthouse al menos 90 en rendimiento, accesibilidad y buenas prácticas en móvil.

## R4 · Interfaz adaptable
1. La interfaz DEBERÁ funcionar desde 360 px de ancho (teléfono) hasta escritorio, sin desplazamiento horizontal.
2. En pantallas anchas, EL SISTEMA DEBERÁ aprovechar el espacio (por ejemplo, navegación lateral en lugar de barra inferior) sin cambiar los flujos.
3. La PWA DEBERÁ respetar las zonas seguras de los teléfonos (muesca, barra de inicio) cuando esté instalada.
4. La PWA DEBERÁ ofrecer modo claro y oscuro según la preferencia del sistema.

## R5 · Componentes estandarizados
1. Todos los componentes de la interfaz web DEBERÁN venir de una biblioteca única del proyecto, con variantes definidas (por ejemplo, botón primario, secundario y destructivo), sin estilos sueltos por pantalla.
2. Colores, tipografía, espacios y radios DEBERÁN venir de **tokens de diseño** únicos, compartidos con la app móvil donde aplique.
3. Cada componente DEBERÁ tener una página en el catálogo de componentes (Storybook) con sus estados: normal, foco, desactivado, error y carga.
4. Los componentes DEBERÁN ser accesibles: navegables con teclado, con foco visible, etiquetas para lectores de pantalla, contraste AA y áreas táctiles de al menos 44 px.

## R6 · Seguridad
1. EL SISTEMA DEBERÁ servir la PWA solo por HTTPS, con cabeceras de seguridad: política de contenido (CSP) que no permita scripts en línea ni de orígenes no autorizados, HSTS, `X-Content-Type-Options`, `Referrer-Policy` y prohibición de mostrarse dentro de marcos de otros sitios.
2. El inicio de sesión DEBERÁ usar Supabase Auth con flujo PKCE, y las redirecciones de autenticación DEBERÁN aceptarse solo hacia los dominios propios.
3. La PWA y la app móvil DEBERÁN contener solo claves públicas; las variables de entorno DEBERÁN validarse al arrancar y la app DEBERÁ negarse a iniciar con una configuración inválida.
4. Toda entrada del usuario y toda respuesta externa DEBERÁN validarse con los esquemas compartidos antes de usarse o guardarse.
5. CUANDO el usuario lo pida desde Perfil, EL SISTEMA DEBERÁ **eliminar su cuenta y todos sus datos**, tras una confirmación.
6. EL SISTEMA DEBERÁ ofrecer una **política de privacidad** accesible sin iniciar sesión.
7. CI DEBERÁ revisar dependencias con vulnerabilidades conocidas y detectar secretos subidos por error; una vulnerabilidad alta o crítica DEBERÁ bloquear el merge.
8. Los registros de errores NO DEBERÁN incluir datos personales ni de salud.

## R7 · Calidad, CI y despliegue
1. Todo el código DEBERÁ formatearse y revisarse automáticamente (formateador y linter) antes de cada commit y en CI.
2. CI DEBERÁ ejecutar, para web, móvil y paquetes compartidos: formato, lint, chequeo de tipos, tests unitarios y de componentes, tests SQL y tests de extremo a extremo de la PWA.
3. Los tests de extremo a extremo DEBERÁN vivir en el repositorio y cubrir los flujos principales de las Specs 001, 002 y 004.
4. CUANDO se abra o actualice un PR, EL SISTEMA DEBERÁ desplegar una **vista previa** de la PWA con su enlace en el PR.
5. CUANDO se fusione en `main`, EL SISTEMA DEBERÁ desplegar la PWA en producción automáticamente.
6. EL SISTEMA DEBERÁ registrar los errores de la PWA en producción en un servicio de monitoreo, sin datos personales.

## R8 · Documentación
1. AGENTS.md, CLAUDE.md y README DEBERÁN describir la nueva estructura, los comandos y las reglas de componentes y seguridad.
2. El README DEBERÁ explicar cómo correr la PWA y la app móvil en local y cómo desplegar.

---

## Decisiones pendientes (propuestas)
| # | Pregunta | Propuesta |
|---|---|---|
| Q1 | Gestor de paquetes y monorepo | **pnpm workspaces + Turborepo** |
| Q2 | Framework web | **Vite + React** (sin servidor propio; todo el backend es Supabase) |
| Q3 | Rutas | **TanStack Router** (rutas con tipos) |
| Q4 | Componentes | **shadcn/ui + Tailwind CSS** (Radix), en un paquete `ui` |
| Q5 | Hosting | **Cloudflare Pages** (gratis, rápido en LatAm, cabeceras y vistas previas) frente a Vercel |
| Q6 | Gráficos web | **Recharts** frente a reutilizar el gráfico SVG propio |
| Q7 | Sin conexión | Shell + lectura de datos en caché; registrar sin conexión queda para después |
| Q8 | Monitoreo de errores | **Sentry** (plan gratuito) |
| Q9 | Tests de la PWA | **Vitest** + Testing Library; la app móvil sigue con Jest |
| Q10 | Dominio | Subdominio gratuito del hosting al inicio; dominio propio cuando se publique |
