# QA Control Center

Aplicación web para **planificar, ejecutar y documentar pruebas de QA** de sistemas. Funciona completamente en el navegador, en un solo archivo HTML, sin instalación ni servidor.

![QA Control Center](screenshot.jpg)

## Funcionalidades

- **Suites organizadas por secciones** (funcionalidades core, API, UI, rendimiento y seguridad…), editables y colapsables.
- **Casos de prueba** con nombre, descripción o criterio de aceptación, **prioridad** (P1, P2, P3) y **etiquetas** (API, UI, PERF, SEC, SMOKE, REG).
- **Estados de ejecución**: Pass, Fail, Skip y Warning, con métricas y barra de progreso en tiempo real.
- **Detalle QA por caso**: pasos para reproducir, resultado esperado vs. obtenido, responsable e ID de bug o ticket (por ejemplo, JIRA-123).
- **Evidencias**: link (Drive, Jira, etc.) e imágenes adjuntas, comprimidas automáticamente para ahorrar espacio.
- **Búsqueda y filtros** por estado, prioridad, etiqueta, bug o responsable.
- **Reordenar pruebas arrastrando** (⠿), dentro de una sección o entre secciones.
- **Reportes**: resumen ejecutivo con tasa de ejecución y de aprobación, resultado por sección y listado de pruebas fallidas.
- **Exportación**: a Excel (CSV), respaldo completo en JSON (incluye imágenes) e impresión o PDF.
- **Importar respaldos** para restaurar o compartir una suite.
- **Auto-guardado** en el navegador, con aviso si el almacenamiento se llena.

## Cómo usarla

1. Descarga `index.html` y ábrelo en Chrome, Edge o Firefox.
2. La primera vez, crea tu **usuario y contraseña** (mínimo 8 caracteres).
3. Ejecuta las pruebas marcando su estado y registra el detalle con 📝 y las evidencias con 🔗.
4. Genera el **Reporte**, exporta a **Excel** o guarda un **Respaldo**.

> Los datos se guardan en el `localStorage` de tu navegador. Exporta un respaldo periódicamente para no perder información si cambias de equipo o limpias el navegador.

## Seguridad

- No hay credenciales en el código. El acceso se crea en cada navegador y solo se guarda un hash **PBKDF2-SHA256 con sal aleatoria**.
- Al ser una app 100% local, el inicio de sesión es una **barrera de privacidad local**, no una autenticación de servidor.
- Los textos que ingresa el usuario se muestran sin ejecutarse como código (protección XSS), y los links de evidencia solo aceptan `http`/`https`.
- La exportación a Excel neutraliza valores que empiezan con `=`, `+`, `-` o `@` (protección contra inyección de fórmulas en CSV).

## Tecnologías

HTML5, CSS3 y JavaScript sin frameworks, con la Web Crypto API, la API de drag & drop de HTML5 y localStorage.

## Autor

**Eduardo López**, Especialista Senior en Soporte TI y QA, con más de 15 años de experiencia.
