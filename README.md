# 📗 Documento de Arquitectura de Software (SAD): Gin Rummy

> **Índice de control del documento final de Diseño de Software.**
> Basado en la plantilla SAD versión ligera 5.0.
> La marca ✅ significa que el punto está **aprobado como definitivo**.

---

## 📊 Progreso

| # | Sección | Aprobados | Total |
|---|---------|:---------:|:-----:|
| 0 | [Portada](#0-portada) | 6 | 6 |
| 1 | [Control y glosario](#1-control-y-glosario) | 7 | 8 |
| 2 | [Drivers](#2-drivers) | 5 | 15 |
| 3 | [Decisiones](#3-decisiones) | 0 | 3 |
| 4 | [Estructura](#4-estructura) | 2 | 5 |
| 5 | [Arquitectura en ejecución](#5-arquitectura-en-ejecución) | 0 | 8 |
| 6 | [Vistas](#6-vistas) | 0 | 6 |
| 7 | [Evaluación, trazabilidad y transición](#7-evaluación-trazabilidad-y-transición) | 0 | 7 |
| 8 | [Anexos y cierre](#8-anexos-y-cierre) | 0 | 5 |
| | **Total** | **20** | **63** |

---

## 🔖 Leyenda

| Marca | Significado |
|:-----:|-------------|
| ✅ | Punto aprobado (definitivo) |
| 🟥 | Punto pendiente de revisión |

**IDs:** cada punto tiene un número fijo (`sección.subsección.punto`). La numeración de las secciones 1 a 7 es la de la plantilla.

**Entrega:** indica en qué entrega pide la plantilla cada subsección.

---

## 0. Portada

### 0.1 Datos de portada
*Entrega: Primera y final*

- ✅ **0.1.1** Proyecto
- ✅ **0.1.2** Equipo e integrantes
- ✅ **0.1.3** Versión del documento
- ✅ **0.1.4** Entrega
- ✅ **0.1.5** Fecha

### 0.2 Índice del documento
*Entrega: Primera y final*

- ✅ **0.2.1** Índice con las secciones y sus páginas

---

## 1. Control y glosario

### 1.1 Control e historial
*Entrega: Primera*

- ✅ **1.1.1** Sistema (nombre y descripción en una línea)
- ✅ **1.1.2** Propósito del documento
- ✅ **1.1.3** Audiencia
- ✅ **1.1.4** Alcance (qué cubre y qué queda fuera)
- ✅ **1.1.5** Historial de versiones

### 1.2 Resumen de la arquitectura
*Entrega: Primera*

- ✅ **1.2.1** Resumen de máximo una página: problema, drivers principales, estructura general, decisiones esenciales y riesgos abiertos

### 1.3 Glosario
*Entrega: Primera*

- ✅ **1.3.1** Términos con su significado en el proyecto

### 1.4 Uso de IA generativa
*Entrega: Primera*

- 🟥 **1.4.1** Una fila por uso significativo: qué pidieron, qué aceptaron y rechazaron, cómo lo verificaron

---

## 2. Drivers

### 2.1 Contexto y frontera
*Entrega: Primera*

- 🟥 **2.1.1** Párrafo: qué está dentro, qué queda fuera y sistemas externos
- 🟥 **2.1.2** Referencia a la vista V-01

### 2.2 Interesados y preocupaciones
*Entrega: Primera*

- 🟥 **2.2.1** Tabla de interesados con preocupaciones que pueden cambiar la arquitectura

### 2.3 Funciones clave
*Entrega: Primera*

- 🟥 **2.3.1** Casos de uso con sus identificadores
- 🟥 **2.3.2** Cuáles son arquitectónicamente significativas y por qué

### 2.4 Restricciones, supuestos y condiciones del negocio
*Entrega: Primera*

- 🟥 **2.4.1** Restricciones
- 🟥 **2.4.2** Supuestos
- 🟥 **2.4.3** Objetivos de negocio
- 🟥 **2.4.4** Condiciones organizacionales
- 🟥 **2.4.5** Qué pasa si cada una cambia o resulta falsa

### 2.5 Escenarios de calidad y árbol de utilidad
*Entrega: Primera*

- ✅ **2.5.1** Entre 8 y 12 escenarios medibles, cada uno con su ficha
- ✅ **2.5.2** Al menos un escenario de seguridad con activo, actor de amenaza y límite de confianza
- ✅ **2.5.3** Árbol de utilidad priorizado por importancia y dificultad

### 2.6 ASR prioritarios
*Entrega: Primera*

- ✅ **2.6.1** Entre 5 y 7 ASR, cada uno con su procedencia y de dónde viene
- ✅ **2.6.2** Si todos vienen de escenarios, explicar en una línea por qué

---

## 3. Decisiones

### 3.1 Índice de decisiones
*Entrega: Primera*

- 🟥 **3.1.1** Entre 4 y 6 ADR con título en forma de decisión, estado y ASR que atiende

### 3.2 Fichas de decisión
*Entrega: Primera*

- 🟥 **3.2.1** Una ficha por ADR: estado, contexto, alternativas, criterios, decisión, consecuencias, riesgos y elementos afectados
- 🟥 **3.2.2** Cada ficha compara al menos dos alternativas reales

---

## 4. Estructura

### 4.1 Módulos y componentes
*Entrega: Primera y final*

- ✅ **4.1.1** Tabla con ID, nombre y tipo, responsabilidad, provee y requiere
- ✅ **4.1.2** Convenciones repetitivas escritas una vez debajo de la tabla

### 4.2 Interfaces críticas
*Entrega: Final*

- 🟥 **4.2.1** Solo interfaces cuyo incumplimiento produce un riesgo real
- 🟥 **4.2.2** Proveedor, usuarios, operaciones y contrato de cada una

### 4.3 Reglas de dependencia
*Entrega: Final*

- 🟥 **4.3.1** Cada regla marcada como permitida o prohibida, con su ADR

---

## 5. Arquitectura en ejecución

### 5.1 Preocupaciones de ejecución
*Entrega: Final*

- 🟥 **5.1.1** Distribución y comunicación
- 🟥 **5.1.2** Datos, estado y propiedad
- 🟥 **5.1.3** Concurrencia y coordinación
- 🟥 **5.1.4** Resiliencia y disponibilidad
- 🟥 **5.1.5** Seguridad y límites de confianza
- 🟥 **5.1.6** Despliegue y entornos
- 🟥 **5.1.7** Observabilidad y operación
- 🟥 **5.1.8** Costo operacional

---

## 6. Vistas

### 6.1 Tipos de vista que usaremos
*Entrega: Primera y final*

- 🟥 **6.1.1** Tabla de tipos de vista, preocupaciones que atiende y representaciones

### 6.2 Vistas
*Entrega: Primera y final*

- 🟥 **6.2.1** V-01 Contexto: ficha y diagrama (primera entrega)
- 🟥 **6.2.2** V-02 Estructura: ficha y diagrama (primera entrega)
- 🟥 **6.2.3** Demás vistas necesarias: ficha y diagrama (entrega final)
- 🟥 **6.2.4** Cada ficha: tipo, para quién y para qué, preocupaciones, notación y leyenda
- 🟥 **6.2.5** Cada vista declara al menos una correspondencia con otra

---

## 7. Evaluación, trazabilidad y transición

### 7.1 Evaluación y trazabilidad de los ASR
*Entrega: Final*

- 🟥 **7.1.1** Una fila por ASR: ADR, elementos, vista, evidencia, resultado y riesgo residual

### 7.2 Evidencias
*Entrega: Final*

- 🟥 **7.2.1** Tabla con cada EV citada
- 🟥 **7.2.2** Al menos una verificación empírica ejecutada
- 🟥 **7.2.3** Al menos una comprobación de conformidad repetible

### 7.3 Riesgos y pendientes
*Entrega: Primera y final*

- 🟥 **7.3.1** Tabla con identificador, tipo, descripción y qué se hará

### 7.4 Transición a Construcción
*Entrega: Final*

- 🟥 **7.4.1** Guía: decisiones que no deben romperse, interfaces críticas, comprobaciones y orden de trabajo
- 🟥 **7.4.2** Tabla de diferencias entre diseño y código, o cómo se comprobarán

---

## 8. Anexos y cierre

### 8.1 Anexos
*Entrega: Primera y final*

- 🟥 **8.1.1** Solo material extenso; ninguna decisión nueva aparece únicamente aquí

### 8.2 Revisión general
*Entrega: Final*

- 🟥 **8.2.1** Se usan solo los identificadores QAS, ASR, ADR, C, V, EV y R
- 🟥 **8.2.2** Cada decisión se escribe una sola vez y las demás secciones la citan
- 🟥 **8.2.3** Las siete secciones están presentes y no hay relleno sin propósito
- 🟥 **8.2.4** Ambos integrantes pueden explicar cualquier decisión

---

## 📝 Bitácora de cambios

| Fecha | Punto | Cambio |
|-------|-------|--------|
| 2026-12-02 | Índice | Se creó el índice a partir de la plantilla. Ningún punto aprobado. |
| 2026-12-03 | 0.1.1 a 0.1.5 | **Aprobados.** Subsección 0.1 (Datos de portada). |
| 2026-12-03 | 0.1 | Se corrigieron en el documento los datos de portada observados tras la aprobación. |
| 2026-12-04 | 1.2.1 | **Aprobado.** En la versión revisada, el resumen no menciona las decisiones esenciales ni los riesgos abiertos. |
| 2026-12-04 | 1.3.1 | **Aprobado.** |
| 2026-12-04 | 2.5.1 a 2.5.3 | **Aprobados.** La versión revisada tiene 14 escenarios; la plantilla pide de 8 a 12. |
| 2026-12-04 | 2.6.1 y 2.6.2 | **Aprobados.** La versión revisada tiene 16 ASR; la plantilla pide de 5 a 7. |
| 2026-12-04 | Índice | Se cambiaron las marcas: ✅ aprobado y 🟥 pendiente. |
| 2026-12-04 | 1.1.1 a 1.1.5 | **Aprobados.** Subsección 1.1 (Control e historial). La 1.4 sigue pendiente. |
| 2026-12-04 | 0.2.1 | **Aprobado.** Índice del documento. Sección 0 completa. |
| 2026-12-04 | 4.1.1 y 4.1.2 | **Aprobados.** En la versión revisada no hay convenciones escritas debajo de la tabla 4.1. |
