# 2026-2 — Lenguajes de Programación

**Periodo:** 2026-2 | **Institución:** UEES | **Vista web:** [index.html](./index.html)

Índice de proyectos desarrollados en la materia **Lenguajes de Programación**. La vista interactiva de esta carpeta se sirve desde `index.html` y enlaza al repositorio independiente del proyecto con su código fuente, capturas y documentación completa.

## Proyectos

### 1. Shoal Feast (`PROYECTO 1-1` · Dic 2026)
* **Estado:** Completado
* **Tecnologías:** `C#` · `Unity 2D` · `Animator` · `Videojuegos`
* **Descripción:** Videojuego arcade 2D de supervivencia y evolución desarrollado junto a José Troya ([@JoseTroya-coder](https://github.com/JoseTroya-coder)). Controlas un pez que debe comer especies de menor etapa para crecer, evolucionar y superar los niveles evitando depredadores.
* **Implementado en el proyecto:**
  * Arquitectura modular con `LevelManager`, `PlayerController`, `FishSpawner`, `EdibleFish` y `AudioManager`.
  * Generación continua mediante corrutinas (`IEnumerator`) y probabilidades ponderadas según la etapa actual del jugador.
  * Registro estático `EdibleFish.ActiveFish` para calcular posiciones seguras de reaparición y gestionar peces activos.
  * Estado global persistente con `DontDestroyOnLoad` (`GameSessionState`) para conservar puntaje, tiempo y peces comidos entre `Nivel 1` y `Nivel 2`, con respaldo al reintentar.
  * Iluminación 2D en aguas profundas (`Nivel 2`) y pantalla de resumen final (`GameSummaryUI`).
* **Repositorio oficial:** [jBrito2002/Shoal-Feast](https://github.com/jBrito2002/Shoal-Feast)

---

[← Volver al portafolio principal](../)
