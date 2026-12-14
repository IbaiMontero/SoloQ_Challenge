# Guía de despliegue y pruebas — mejoras de rendimiento, logos y álbum

Esta guía recoge qué se ha cambiado en el código, qué se vio en la web real y los pasos exactos para ponerlo en producción y comprobar que funciona. **Los cambios están solo en los archivos locales: nada está desplegado todavía.**

## 1. Lo que se comprobó en la web real

Se abrió la URL de la app como invitado ("Acceso libre"), sin iniciar sesión de admin.

- **La carga inicial tarda unos 40-50 segundos** hasta que aparecen los datos. Durante ese tiempo solo se ve "Cargando base de datos…". Confirma que la lentitud es real y viene sobre todo de la llamada `getAllDashboardData`.
- **El pie de la web indica v15.4.1.** Ese texto también está así en `LeagueMenu.html` local (el README habla de v16.x), así que no sirve para saber si lo publicado coincide con el repositorio. Si dudas, haz un `clasp pull` en una carpeta aparte y compara antes de subir.
- **Hay logos rotos** en "Próximo enfrentamiento" (se ven iconos de imagen vacía). Los logos son URLs externas que ya no responden.
- No se probó nada de admin (bolsa de equipos, logos, temporada), así que esas funciones solo están revisadas leyendo el código.

## 2. Qué se ha cambiado (resumen)

| Área | Cambio |
|---|---|
| Clasificación | Los partidos de playoffs (`PO-*`) ya no suman a la clasificación regular ni al desempate. |
| Bolsa de equipos | Editar y borrar son solo admin (botones y servidor). El borrado ya acepta la clave de sesión. |
| Logos | Subida de imagen (admin) a una carpeta de Drive `WPL_Logos`, en el modal de edición de la bolsa; botón 📷 en la clasificación para cambiar el logo de un equipo ya creado. Los logos rotos caen al icono por defecto. |
| Rendimiento | Caché del servidor (90 s) solo en la primera carga; reparación de series BO3 en lote; sin `pingServer()` al arrancar; el bracket de playoffs solo se pide al abrir esa pestaña; limpieza de logs de una sola pasada. |
| Mantenimiento | Pestaña "⚡ Rendimiento" en el gestor de temporada: diagnóstico y archivado de partidas antiguas a `MATCHES_ARCHIVE`. |
| Temporada | "Finalizar temporada y crear álbum": guarda `SEASON_ALBUM` (campeón, subcampeón, 3.º, roster, MVP, final) y el Top 4. Vista del álbum en el Salón de la Fama. Crear una liga nueva se aborta si el archivado falla. |
| Datos | La etiqueta de temporada pasa a `TOURNAMENT_INFO!B9`; `B7` queda solo para la fecha de inicio de jornada. |

Archivos modificados: `Code.js` y `LeagueMenu.html`.

## 3. Antes de desplegar

1. **Haz una copia del Spreadsheet** (Archivo → Hacer una copia). Es obligatoria antes de archivar partidas.
2. **Guarda también el código actualmente publicado** (copia de `Code.js` y `LeagueMenu.html` del editor de Apps Script) para poder volver atrás.
3. Anota el tiempo de carga actual (unos 40-50 s) para comparar después.

## 4. Desplegar

Este equipo no tiene Node ni `clasp`, así que hay dos caminos.

**Opción A — con clasp (en una máquina con Node):**

```bash
npm install -g @google/clasp
clasp login
clasp push
```

El proyecto ya trae `.clasp.json` con el `scriptId`.

**Opción B — a mano:** abre el proyecto en el editor de Apps Script y pega el contenido de `Code.js` y de `LeagueMenu.html` sobre los archivos existentes.

**En ambos casos, publica una nueva versión** para conservar la misma URL:

1. Implementar → Administrar implementaciones.
2. Edita la implementación de la aplicación web existente.
3. Versión: **Nueva versión** → Implementar.

Si creas una implementación nueva, la URL cambia y los enlaces antiguos dejan de ser los actuales.

**Autorizar Drive (una sola vez):** en el editor, ejecuta `authorizeTeamLogoDrive` y acepta el permiso de Google Drive. Las funciones terminadas en `_`, como `_getLogoFolder_`, son privadas y no aparecen en el selector de ejecución. Sin esta autorización la subida de logos fallará.

## 5. Pruebas, en este orden

1. **Carga como invitado.** Entra en la web y cronometra. La primera visita tras desplegar es lenta (sin caché); recarga y debería ser claramente más rápida durante los siguientes 90 s.
2. **Diagnóstico.** Entra como admin → 🗂️ TEMPORADA → pestaña ⚡ Rendimiento → "Ejecutar diagnóstico". Apunta:
   - segundos de carga sin caché y tamaño del payload;
   - filas de `MATCHES` y de `LOGS`;
   - reparto de `MATCHES` por temporada.
3. **Columna de temporada de MATCHES.** Mira en el diagnóstico si el reparto sale con valores de temporada reales (p. ej. `S1`) y no con textos largos o `(vacía)`. Si sale mal, **no archives** todavía (ver sección 7).
4. **Bolsa de equipos.** Sin sesión de admin no deben verse los botones ✏️ ni 🗑️. Con admin, edita un equipo de prueba, sube un logo, guarda y comprueba que se ve; borra un equipo de prueba.
5. **Logo de un equipo de la liga.** Con admin, pulsa 📷 junto a un equipo de la clasificación y sube una imagen.
6. **Playoffs.** Juega o simula un partido de playoffs de prueba y confirma que **no cambia** la clasificación regular.
7. **Álbum.** En una copia del Spreadsheet, pulsa "Finalizar temporada y crear álbum". Revisa la hoja `SEASON_ALBUM` y la sección "Álbum de los Recuerdos" en Salón de la Fama.
8. **Crear liga nueva.** Comprueba que, si el archivado falla, la liga no se crea y no se borra nada.

## 6. Cómo resetear y agilizar (orden recomendado)

1. Ejecuta el **diagnóstico** y decide con datos.
2. Si `MATCHES` tiene muchas filas de temporadas anteriores: **copia del Spreadsheet** → "Archivar partidas antiguas". Mueve esas filas a `MATCHES_ARCHIVE` (no se borran, se trasladan). La temporada actual no se toca.
3. Si `LOGS` es grande: ejecuta `cleanUpLogs` (conserva las últimas 500 filas) y considera programarla con un activador semanal.
4. No borres a mano: `Liga_Wallets`, `BATTLE_PASS`, `Liga_Bets` sin resolver, `PLAYERS`, `CONFIG`, `INVENTORY`, `PORTFOLIO` ni las hojas `SEASON_*`.

## 7. Riesgos y puntos a vigilar

- **Columna de temporada de MATCHES.** Algunas funciones antiguas (`updateRanking`, `getStatsDataForWeb`) toman la *última* columna como temporada, pero las filas nuevas llevan la temporada en O y un JSON en P. El archivado busca la columna por cabecera (`Season`/`Temporada`) y, si no existe, usa la O. Verifica en la hoja real antes de archivar.
- **Caché de 90 s.** La primera carga puede mostrar datos de hasta 90 s de antigüedad. Las recargas tras una acción y los cambios de resultado, playoffs, logos y liga nueva la invalidan.
- **Permiso de Drive.** Las imágenes quedan en una carpeta con enlace público de solo lectura.
- **Borrado de la bolsa solo admin.** El capitán ya no puede borrar su propio anuncio.
- **Todo está sin ejecutar.** Los cambios se revisaron leyendo el código, no se han ejecutado en Apps Script. Si algo falla, el error aparece en Ejecuciones del editor o en la consola del navegador.

## 8. Volver atrás

Si algo va mal: Implementar → Administrar implementaciones → edita la implementación y elige la **versión anterior**. Las hojas nuevas (`MATCHES_ARCHIVE`, `SEASON_ALBUM`) pueden quedarse; no afectan a la versión antigua.

## 8 bis. Bajas de equipo, plantilla y etiquetas (nuevo)

**Qué hace**
- **Baja de equipo:** el admin abre el perfil del equipo (clic en la clasificación) → "✏️ Editar equipo / cambios / baja" → "Dar de baja". El equipo pasa a *retirado*, sale de podios y playoffs, y sus partidos **pendientes de liga** se cierran con derrota técnica 2-0 para el rival (se pagan apuestas y pickems como un resultado normal y se publica el resultado en Discord). Los partidos ya jugados se mantienen. **Los partidos de playoffs no se tocan:** la web te lista los que debes resolver a mano.
- **Perfil de equipo:** muestra la plantilla inicial (hasta 9), destaca el Riot ID del capitán y muestra su Discord, los cambios disponibles (máx. 2) con su historial, las etiquetas de temporadas anteriores y un aviso si el equipo está retirado. El PIN de equipo y capitán es compartido. El admin puede editar el perfil; el capitán también puede proponer cambios con ese PIN. Ambos pueden actualizar el usuario y el Discord del capitán. Los antiguos IDs de rol de Discord se conservan en la hoja.
- **Cambio de jugador:** se registra sale/entra, gasta 1 cambio y queda en el historial. Las partidas del jugador que sale siguen contando para su equipo (si no, pasarían a "Agente Libre").
- **Etiquetas:** al pulsar "Finalizar temporada y crear álbum" se guardan por separado en `SEASON_BADGES` los tres primeros de cada división regular y los resultados de playoffs. Se guardan por **nombre de equipo**, así sobreviven al reset de la liga. Si ya finalizaste una temporada antes, usa "🏷️ Regenerar etiquetas desde el álbum" en la pestaña Rendimiento: recupera la fase regular desde `SEASON_PODIUMS` y los playoffs desde `SEASON_ALBUM`.

**Datos nuevos:** `TOURNAMENT_TEAMS` usa N a Q para el perfil de plantilla y S a T para el Riot ID y Discord del capitán. En una liga ya creada, las columnas se preparan automáticamente al abrir/editar un equipo. La columna L con IDs de rol de Discord se conserva.

**Pruebas recomendadas (en una copia del Spreadsheet):**
1. Abre el perfil de un equipo como invitado: no debe verse ningún botón de edición.
2. Como admin, rellena la plantilla inicial y guarda; registra un cambio y comprueba que baja a "1 / 2" y que el jugador que salió aparece tachado.
3. Da de baja a un equipo de prueba con partidos pendientes: comprueba las derrotas técnicas, que aparece "RETIRADO" en la clasificación y que ya no entra en el seeding de playoffs.
4. Finaliza la temporada y revisa `SEASON_BADGES` y el perfil de los equipos del podio.

**Ten en cuenta:**
- La plantilla de **Fantasy** y la lista de jugadores no filtran equipos retirados.
- Cambiar el **nombre** de un equipo actualiza los partidos de la liga actual, pero las etiquetas ya guardadas siguen con el nombre antiguo.
- Una baja **no se puede deshacer** desde la web (habría que cambiar `Status` a `ACTIVE` y revertir los resultados a mano en la hoja).

## 8 ter. Gestión de la liga para admins (nuevo)

Entra como admin → 🗂️ TEMPORADA. Ahora se abre en la pestaña **🧭 Panel**:

- **Resumen de pendientes:** resultados propuestos por confirmar, partidos pendientes sin fecha acordada, equipos con datos incompletos (plantilla, PIN, Riot ID y Discord del capitán, logo) y el estado de los 5 grupos de playoffs.
- **Confirmar como admin:** botón "Confirmar" junto a cada resultado propuesto; procesa los `.rofl` adjuntos sin necesitar el PIN del capitán rival.
- **Reabrir un partido jugado:** escribe su ID (p. ej. `M12`); queda 0-0 y pendiente. No vale para playoffs. Las apuestas y pickems ya pagados **no** se revierten.
- **Cargar plantillas en bloque:** pega una línea por equipo con el formato `Nombre del equipo: jugador1, jugador2, …` (máx. 9), pulsa "Previsualizar" y después "Aplicar". Fija la plantilla inicial y la actual; si un equipo ya tiene cambios registrados, solo actualiza la inicial.

**Pruebas (en una copia del Spreadsheet):**
1. Abre el Panel y comprueba que los contadores cuadran con `TOURNAMENT_MATCHES` y `TOURNAMENT_TEAMS`.
2. Confirma como admin un resultado propuesto de prueba.
3. Reabre un partido de prueba y comprueba que la clasificación se recalcula.
4. Carga plantillas con "Previsualizar" y luego "Aplicar"; revisa el perfil de un equipo.

**Rendimiento añadido en esta ronda:** el dashboard ya no repite el parseo del JSON de cada partida ni la normalización de nombres en cada pasada.

## 8 quater. Velocidad, cierre de temporada y equipos (última ronda)

**Velocidad**
- **Precalentado de la web:** 🗂️ TEMPORADA → ⚡ Rendimiento → "🔥 Activar". Crea un temporizador (cada 10 min) que recalcula el dashboard y lo deja en caché; la caché dura 12 min y las acciones la invalidan (resultados, fechas, propuestas de resultado, `.rofl`, playoffs, logos, equipos, liga nueva). **Actívalo una vez tras desplegar** (la primera ejecución tarda lo que tardaba la carga lenta). También se crea al ejecutar `createMaintenanceTriggers`.
- **Adelgazar datos de partidas:** mismo sitio, botón "🪶". Deja los datos de los gráficos del acta solo en la primera fila de cada partida (antes se repetían en ~10 filas). Las partidas nuevas ya se guardan así. Primero hace una simulación y pide confirmación; si hay mucho, puede pedirte pulsarlo más de una vez. **Haz copia del Spreadsheet antes.** Después comprueba el acta (gráfico de oro y eventos) de una partida antigua y otra nueva.

**🔚 Cerrar temporada (asistente)** — 🗂️ TEMPORADA → pestaña "Cerrar temporada". Pasos en orden:
1. Revisar pendientes (resultados por confirmar, partidos sin fecha, playoffs abiertos).
2. Finalizar y crear el álbum (campeones, podios y etiquetas).
3. **Devolver las apuestas abiertas** a sus carteras (estado `REFUNDED`) y **archivar los votos** (`TOURNAMENT_VOTES`, `PICKEMS_WEEKLY`, `TOURNAMENT_MVP_VOTES` pasan a `*_ARCHIVE`). Esto evita que los votos de la temporada cerrada aparezcan en los partidos de la liga nueva, que reutilizan los IDs `M1, M2…`.
4. Subir de temporada (`CONFIG!B2`: S1 → S2 o la etiqueta que indiques).
5. Archivar las partidas de la temporada cerrada (a `MATCHES_ARCHIVE`). Se hace después del paso 4 porque archiva lo que no es de la temporada actual. Si se reintenta tras un fallo, no vuelve a copiar filas idénticas que ya estén en el archivo; limpia el contenido de `MATCHES` sin borrar filas estructurales.
6. Ir a "Nueva Liga" (el constructor existente).

Decisión tomada por mí al no tener tu respuesta: las apuestas abiertas se **devuelven** (no se anulan sin más). Si prefieres otra cosa, se cambia en `closeSeasonBetsAndVotes`.

**Equipos**
- En el perfil, el admin puede ahora **reactivar** un equipo retirado y **deshacer el último cambio de jugador** (recupera 1 cambio). Reactivar no revierte las derrotas técnicas: reabre esos partidos desde el Panel.
- Al **renombrar** un equipo, sus etiquetas (`SEASON_BADGES`) pasan al nombre nuevo; el álbum conserva el nombre de entonces.

**Pruebas (en una copia del Spreadsheet):** activar el precalentado y comprobar que la web carga rápido al abrirla en una ventana nueva; recorrer los 6 pasos del cierre con datos de prueba y revisar `Liga_Bets`, `Liga_Wallets`, las hojas `*_ARCHIVE` y `CONFIG!B2`; reactivar un equipo y deshacer un cambio.

**No hecho (y por qué):** cargar `Fantasy.html` bajo demanda (varias de sus funciones se usan desde `LeagueMenu.html` y no puedo probarlo aquí; riesgo de romper Fantasy), Tailwind compilado (necesita Node) y fusionar las pasadas sobre MATCHES (el cambio más delicado; ya se memoizan el parseo y los nombres).

## 8 quinquies. Fantasy desactivado y divisiones configurables

**Fantasy escondido.** Con `FANTASY_ENABLED = false` (en `Code.js`, junto a `include`):
- `LeagueMenu.html` no incluye `Fantasy.html` (81 KB de HTML/JS que ya no se descargan ni se evalúan) y no muestra su acceso ni su formulario de login.
- Los activadores `payFantasyRound`, `weeklyFantasyReset` y `resolveMarketBids` salen sin hacer nada (no hace falta borrarlos).
- Resolver un partido ya no escribe notificaciones en `Fantasy_Transactions`.
- Para reactivarlo: cambia la bandera a `true` y vuelve a desplegar. Nada de sus datos se ha tocado.

**Divisiones configurables** (🗂️ TEMPORADA → 🏗️ Nueva Liga):
- Ya no están fijas las 6 divisiones. El constructor parte de Premier, Aspirante, Élite, Promesas y Academia, y puedes **➕ añadir** divisiones, **🗑️ quitar** las vacías y **➗ dividir** una en dos grupos (p. ej. "Promesas" → "Promesas A" + "Promesas B", repartiendo los equipos alternados; luego los puedes mover).
- Los playoffs se **derivan solos** de las divisiones creadas:
  - Una división con **2 grupos** (Promesas A/B, o Aspirante A/B): doble eliminación, top 3 de cada grupo, seeding fijo (1ºA-2ºB, 2ºA-1ºB; los 3.º al lower bracket).
  - Una división con **1 grupo**: semifinales con el top 4 (el 1.º elige rival) + final + 3er puesto. Premier: doble eliminación, top 6.
- Para esta temporada: **Aspirante** (1 grupo, semifinales top 4) y **Promesas** (2 grupos, doble eliminación). Al crear la liga, la confirmación te enseña los playoffs resultantes y avisa si algún grupo tiene pocos equipos.
- Una división nueva con otro nombre se trata igual (1 grupo = semifinales). Más de 2 grupos en una misma división no está soportado (solo se usarían los 2 primeros).
- Las divisiones de la liga ya creada se leen de la hoja `TOURNAMENT_TEAMS`, así que una liga antigua con "Aspirante A/B" sigue funcionando.

**Pruebas (en una copia):** crear una liga de prueba con Aspirante (1 grupo) y Promesas A/B; comprobar el selector de divisiones, la clasificación por grupo y que en Playoffs aparecen "Aspirante" (semifinales) y "Promesas" (doble eliminación con 3+3); activar ambos y jugar un partido de cada uno.

## 8 sexies. Podios por fase y datos del capitán

- El perfil de equipo separa las etiquetas de **Fase regular** y **Playoffs**. Al cerrar una temporada se guardan por separado los tres primeros de cada división regular y los resultados de cada bracket; la columna `Stage` de `SEASON_BADGES` identifica la fase. En etiquetas antiguas sin esa columna, la fase se infiere comparando equipo, posición, temporada y división con `SEASON_PODIUMS` y `SEASON_ALBUM`; así un podio regular no queda etiquetado como playoff solo porque ambas fases sean de la misma división.
- Si faltan medallas regulares en una temporada ya cerrada, ejecuta "🏷️ Regenerar etiquetas desde el álbum": importa también las posiciones 1.ª a 3.ª de `SEASON_PODIUMS` y añade las que falten sin duplicar playoffs.
- El constructor de liga conserva el Riot ID y Discord del capitán al incorporar equipos de `TEAM_POOL` o al mover equipos de la liga anterior. Si el perfil aún no tiene esos datos, los recupera de la bolsa cuando están disponibles.
- El administrador puede editar ambos campos desde el perfil del equipo → **Editar equipo, capitán/Discord, cambios / baja**. Para comprobar un cambio, edita y guarda el contacto; el perfil lo vuelve a cargar directamente desde la hoja.

## 9. Pendiente (no hecho a propósito)

- **Reducir el JSON de las partidas .rofl** (la columna P repite datos en ~10 filas por partida). Es la mayor mejora que queda, pero afecta a quien lo lee (p. ej. Match_Inspector) y conviene revisarlo antes.
- **Tailwind compilado** en lugar del CDN: necesita un paso de build con Node.
- **Carga diferida de Fantasy.html** (81 KB que se evalúan siempre).
- **Fusionar las pasadas sobre MATCHES** dentro de `getAllDashboardData` (ahora son ~5). Da más velocidad, pero es el cambio más delicado.
- **Subida de logo desde el formulario público de inscripción**: sigue siendo una URL de texto.
- **Seguridad:** la clave de admin viaja en cada llamada y es una clave fija en el código. Conviene cambiarla y moverla a las propiedades del script.
