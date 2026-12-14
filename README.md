# 🏆 Wargods Premier League - Ecosystem v16.9 (Master Edition)

**Wargods Premier** es el motor de gestión competitiva definitivo para League of Legends. Es un ecosistema masivo que transforma Google Sheets en una plataforma de eSports de alto rendimiento, integrando analíticas avanzadas, economía virtual, sistemas sociales y gamificación profunda.

---

## 🚀 Módulos Principales

### 1. 🕹️ Centro de Mando (Command Center)
La puerta de entrada a la plataforma. Un hub moderno que unifica todas las experiencias:
*   **Events Hub**: Acceso a la bolsa de valores, tienda y misiones.
*   **Ranking Oficial**: Clasificación de jugadores, medallero y estadísticas de temporada.
*   **Centro de Datos**: Analíticas Pro para equipos y analistas.
*   **Ligas y Torneos**: Gestión integral de brackets y enfrentamientos competitivos. Las ligas nuevas comienzan en preparación: cada equipo crea un PIN y completa su perfil; un administrador inicia la competición cuando todos tienen PIN. Después, los cambios de perfil enviados por capitanes quedan pendientes de aprobación en la gestión de temporada.
*   **Archivo Histórico**: Sistema "Ghost Filter" para navegar entre temporadas actuales y pasadas.

### 2. 📊 Engine de Puntuación "SoloQ Pro" (v13.0)
Un sistema de backend ultra-detallado en `Code.js` que analiza cada partida vía **Riot API**:
*   **Scoring Multidimensional**: Puntos por victoria/derrota, MVP (OP.GG), KDA, objetivos (épicos, placas, torres), y rendimiento temprano (CS/Oro/XP @10).
*   **Bonos de Rol**: Recompensas específicas para Tanques (daño mitigado), Supports (protección/curación) y Junglas (robos de objetivos).
*   **Misiones Secretas**: Logros ocultos como el "888", "777", "Comeback" (7k oro desventaja) o "Throw" (pérdida de ventaja masiva).
*   **Sistema de Tiers**: 8 rangos evolutivos desde "El Pozo" (<0 pts) hasta "Omnipotencia" (1500+ pts), pasando por materiales míticos y cósmicos.

### 3. 💸 Ecosistema Económico & Social
*   **Wargods Wall Street**: Mercado de valores en tiempo real donde los usuarios invierten en jugadores basados en su rendimiento.
*   **Casino de la Liga**: Sistema de apuestas dinámico con cuotas calculadas algorítmicamente.
*   **La Forja**: Sistema de crafteo donde los jugadores usan materiales para crear objetos y mejoras.
*   **La Purga**: Mecánica de Battle Royale/Supervivencia integrada en la liga.
*   **El Vestuario**: Chat de proximidad (Trash Talk) limitado a 140 caracteres con auto-borrado.

### 4. 🎁 Progresión y Gamificación
*   **Battle Pass**: Sistema de niveles con XP por actividad, desbloqueando títulos y cosméticos.
*   **Daily Roulette**: Ruleta de premios diaria para fomentar el login recurrente.
*   **Salón de la Fama**: 20 récords absolutos con generación dinámica de medallas y "Cromos" de jugador exportables.
*   **Pick'em**: Sistema de predicciones semanales con recompensas en WG Coins.

### 5. 🔬 Centro de Datos Avanzado
Suite de herramientas de análisis:
*   **Team Scouting**: Comparativa H2H de macro-estadísticas entre equipos.
*   **Synergy Dashboard**: Análisis de parejas de campeones y winrates combinados.
*   **Match Inspector**: Desglose técnico de cada partida registrada.
*   **Behavior Dashboard**: Análisis del estilo de juego y "momentum" de los jugadores.

---

## 🛠️ Stack Tecnológico

*   **Backend**: Google Apps Script (JavaScript V8) + Gemini AI (Match Analysis).
*   **Base de Datos**: Google Sheets (Relacional con +15 hojas activas).
*   **Frontend**: HTML5, Vanilla JS, CSS3 (Custom Design) + Tailwind CSS (Components).
*   **Librerías**: 
    *   `Chart.js`: Visualización de datos y radares.
    *   `html2canvas`: Generación de promociones y cromos.
    *   `Twitch API`: Integración de directos y programación de streams.

---

## 📂 Estructura del Proyecto

```bash
├── index.html           # Command Center (Main Entry)
├── LeagueMenu.html      # Dashboard Principal (Liga, Stats, Social)
├── Fantasy.html         # Sistema de Managers Independiente
├── Code.js              # El "Cerebro" (Riot API, Scoring, Economía)
├── Centro_de_Datos/     # Suite de Analíticas
│   ├── GlobalDashboard.html
│   ├── BehaviorDashboard.html
│   ├── SynergyDashboard.html
│   └── Match_Inspector.html
└── ...                  # Diálogos y Modales (Roulette, Profile, etc.)
```

---

## ✒️ Créditos

Desarrollado para la **Wargods Premier League**.  
*Versión Actual: 17.1 (Master Edition) - "Deployment & Sync Update"*
*(Última actualización: 28 de Julio)*

### 🆕 Novedades Recientes (v17.1):
- **Despliegue a Producción**: Sincronización completa de los últimos cambios de código (local a Apps Script) y creación de un nuevo despliegue (versión de implementación) para asegurar que las aplicaciones web estén completamente actualizadas.

### Novedades Anteriores (v17.0):
- **Rediseño del Perfil de Jugador (`PlayerProfile.html`)**: Actualización completa de la interfaz gráfica incorporando CSS más pulido, un nuevo layout en cuadrícula para las estadísticas de impacto, rendimiento e integración óptima de badges dinámicos temáticos según el rol del jugador. 
- **Generador de Cromos Mejorado (`LeagueMenu.html`)**: Refactorización absoluta del renderizado de las cartas (cromos) de los jugadores usando plantillas con mejor modularidad. Mejorada la estética visual del cromo integrando fondos con gradientes modernos, capas enriquecidas, escudos de equipo con ajuste dinámico, y datos distribuidos para mejorar la legibilidad al exportar la imagen.

### Novedades Anteriores (v16.9):
- **Leaderboards Avanzados (`Code.js` & `LeagueMenu.html`)**: Incorporado el sistema para leer, procesar y renderizar estadísticas avanzadas de jugadores (CS/Min, G/M, Kp%, VSN, etc.) directamente desde Google Sheets (Columnas Q-Z).
- **Corrección de Huso Horario Global (`Code.js`)**: Solucionado un problema crítico de desincronización de horas (+9 horas) extrayendo el huso horario original del documento.
- **Parseo de Fechas & VODs (`LeagueMenu.html`)**: Refactor completo para la gestión local de las fechas, eliminando bugs en el render de las horas.

### Novedades Anteriores (v16.7):
- **Actualización de Datos Base**: Nuevos perfiles de jugador, detalles de partidas y core logic optimizado con la última recolección de estadísticas de la liga.
- **Player Profile**: Mejoras integradas para manejar el nuevo formato de detalles de jugador.
- **Match Details**: Sincronización de los últimos resultados y analíticas post-partida.

### Novedades Anteriores (v16.6):
- **Parser Avanzado (RoflParser)**: Extracción masiva de estadísticas detalladas (tipos de kills, CS en jungla, runas, hechizos, visión y daño) para métricas avanzadas. Integración de extracción de objetivos individuales por jugador.
- **Salón de la Fama Extendido**: Ampliación de 15 a 20 récords épicos en el `LeagueMenu`, añadiendo métricas como Más Curación, Control de Masas, Primera Sangre, Mejor Winrate y Más Puntos (Media).
- **Mejoras en LeagueMenu**: Corrección de offset de zona horaria en el temporizador del Pick'em, inclusión de baneos en el resumen post-partida y ampliación del Team Scouting H2H con estadísticas de CS y KP.
- **Perfil de Jugador Mejorado**: Nuevo diseño responsivo para la Pool de Campeones incluyendo total de partidas y porcentaje de victorias. Desglose del detalle de KDA y soporte para cromos con División y Equipo.
- **Core (Code.js)**: Optimización asíncrona para la generación de imágenes y adaptaciones en los endpoints de recolección de estadísticas.
