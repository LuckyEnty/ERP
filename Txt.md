# Resumen

Implementación del agente inteligente **ISA95-TxGuard B2MML** (`Agente_Integridad_Transacciones-182068.py`) para garantizar la integridad transaccional ACID, la idempotencia operativa, la sincronización temporal (NTP/PTP), el no repudio mediante firmas SHA-256 y la trazabilidad genealógica de manufactura bajo el estándar ANSI/ISA-95 / B2MML, complementado con un Knowledge Graph de auditoría y rastreo en cascada en Neo4j (`grafo_isa95-182068.cypher`).

Closes #341

# Actividades Realizadas

- **Investigación:** Análisis de integridad transaccional en mensajería B2MML, tolerancias de sincronización por nivel jerárquico ISA-95 (`L0`–`L4`), control de concurrencia exclusivo y trazabilidad genealógica de materiales.
- **Diseño:** Modelado del esquema relacional transaccional (`isa95_event_log`, `material_lots`, `genealogia_ensamble`, `equipos_mes`) y del Knowledge Graph en Cypher (`Proveedor`, `Lote`, `Componente`, `Equipo`, `Caja`, `EventoB2MML`, `AlertaIntegridad`).
- **Implementación:** Desarrollo en Python 3 de la clase `AgenteIntegridadB2MML` (`Agente_Integridad_Transacciones-182068.py`) con transacciones atómicas (`BEGIN IMMEDIATE` / `COMMIT` / `ROLLBACK`), validación de reloj maestro, monotonía secuencial (`EV-X-002`), cuarentena en cascada por lotes no conformes (`EV-L3-009`), compuertas de calidad Burn-in/empaque (`EV-L3-006` / `EV-L3-011`) y firma determinista SHA-256, además de la documentación completa en `README-182068.md` y `Documentacion_Tecnica-182068.md`.
- **Pruebas:** Ejecución de escenarios controlados validando flujo nominal completo (`COMMIT`), omisión de retransmisiones duplicadas (`IDEMPOTENTE`), rechazo por reloj adelantado (`ErrorSincronizacionReloj`), bloqueo de lote con cuarentena automática en cascada y bloqueo de empaque por compuerta de calidad (`ROLLBACK`), junto con consultas de rastreo en Neo4j Aura.

# Evidencias

### 1. Ejecución de pruebas del agente `ISA95-TxGuard B2MML` en consola
![Ejecución Python](https://raw.githubusercontent.com/LuckyEnty/ERP-simulator/feature/182068/Integridad_de_las_transacciones/IA_LM/182068/evidencias/Captura%20de%20pantalla%202026-11-30%20174919.png)

### 2. Knowledge Graph de trazabilidad genealógica y alertas en Neo4j
![Grafo Neo4j](https://raw.githubusercontent.com/LuckyEnty/ERP-simulator/feature/182068/Integridad_de_las_transacciones/IA_LM/182068/evidencias/Captura%20de%20pantalla%202026-11-30%20175026.png)

*(Nota: Las evidencias originales también se encuentran respaldadas dentro de `Integridad_de_las_transacciones/IA_LM/182068/evidencias/`).*

# Resultado Obtenido

Se integra al ecosistema del proyecto ERP un agente autónomo especializado en la integridad operativa y manufactura ISA-95/B2MML que complementa sin traslape los módulos comerciales existentes, detectando y revirtiendo transacciones desfasadas, duplicadas o contaminadas antes de comprometer la trazabilidad del sistema y documentando cada dictamen con firmas criptográficas verificables y visualización en grafos.
