# Estado (22-dic-2026; modelos y cifras del 17-nov-2026)

- **Versión 1.1.0** publicada en `main` de GitHub (PR #2). Repositorio público: NowMarket; paquete `mercado_al_dia`.
- **Auditoría independiente cerrada.** Corregidos: lista de entrenamiento con datos hasta el origen, orden de
  CQR y bootstrap de bloques circulares (D-030). Línea base anterior en `models/registro_antes/` y etiqueta
  `estado-auditado`.
- **Desplegado:** ingenuo calibrado en 1, 2 y 3 meses. LightGBM no supera la valla en validación.
- **Pruebas:** 74 pasan (con `.[dev,dl]`; sin JAX, 71 y 3 omitidas); CI en Windows y Linux, Python 3.11 y 3.12.
- **Ventana de prueba 2023-11 a 2026-09: gastada** (usada dos veces). Una decisión nueva necesita datos posteriores.
- **Hallazgo 7: cerrado** el 22-dic-2026 con `saltos_con_hueco` (D-031). El panel y las cifras no cambian.
- **Sin corregir:** comparaciones múltiples en la regla, versiones de los datos y de la NOAA, y el horizonte
  real a 1 mes (2 a 3 semanas).
- **No hecho:** actualizar la página publicada en claude.ai (D-028).
- **Dato sospechoso:** pastas de Paloquemao, 2024-02, 394 $/kg; se conserva sin cambios.
