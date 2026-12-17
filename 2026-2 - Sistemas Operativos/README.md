# 2026-2 — Sistemas Operativos

**Periodo:** 2026-2 | **Institución:** UEES | **Vista web:** [index.html](./index.html)

Índice de proyectos y prácticas desarrolladas en la materia **Sistemas Operativos**. La vista interactiva de esta carpeta está en `index.html` y enlaza al repositorio colaborativo del proyecto.

## Proyectos

### 1. Visualizador de Concurrencia (`PROYECTO 2-1` · Dic 2026)
* **Estado:** Completado
* **Equipo:** Jose Rafael Brito ([@jBrito2002](https://github.com/jBrito2002)) y Jose Ruiz ([@lukassoap](https://github.com/lukassoap))
* **Tecnologías:** `Python` · `Flask` · `threading` · `HTML`
* **Descripción:** Aplicación web didáctica de cajeros automáticos para simular transacciones concurrentes y comparar en tiempo real el comportamiento de hilos con y sin exclusión mutua (`threading.Lock`).
* **Implementado en el proyecto:**
  * Comparación visual entre ejecuciones **Con Lock** (`threading.Lock`) y **Sin Lock** sobre cuentas bancarias simuladas, evidenciando condiciones de carrera e integridad del saldo.
  * Soporte para recurso compartido **Básico** (`int`) y **Complejo** (`dict` con `id`, `saldo`, `estado` e `historial` de movimientos).
  * Traza paso a paso de cada hilo (`Thread-1 · Cajero 1`, `Thread-2 · Cajero 2`, etc.) mostrando operación, estado antes, resultado y estado después.
  * Interfaz web en Flask con simulador interactivo y matriz comparativa de las 4 versiones.
* **Repositorio oficial:** [lukassoap/Sistemas-Operativos-Cajeros-Autom-ticos](https://github.com/lukassoap/Sistemas-Operativos-Cajeros-Autom-ticos)

---

[← Volver al portafolio principal](../)
