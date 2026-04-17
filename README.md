# Guía Completa de PMBOK
> Project Management Body of Knowledge — Referencia para Ingeniería de Software

**Fuente:** Project Management Institute (PMI)  
**Versión de referencia:** PMBOK 7.ª edición  
**Audiencia:** Estudiantes e ingenieros de software  

---

## Tabla de Contenidos

1. [¿Qué es el PMBOK?](#1-qué-es-el-pmbok)
2. [¿Qué es un Proyecto?](#2-qué-es-un-proyecto)
3. [La Triple Restricción](#3-la-triple-restricción)
4. [Los 5 Grupos de Procesos](#4-los-5-grupos-de-procesos)
5. [Las 10 Áreas de Conocimiento](#5-las-10-áreas-de-conocimiento)
6. [Grupo de Inicio (detalle)](#6-grupo-de-inicio-detalle)
7. [Grupo de Planificación (detalle)](#7-grupo-de-planificación-detalle)
8. [Grupo de Ejecución (detalle)](#8-grupo-de-ejecución-detalle)
9. [Grupo de Monitoreo y Control (detalle)](#9-grupo-de-monitoreo-y-control-detalle)
10. [Grupo de Cierre (detalle)](#10-grupo-de-cierre-detalle)
11. [Documentos Clave del PMBOK](#11-documentos-clave-del-pmbok)
12. [Herramientas y Técnicas Esenciales](#12-herramientas-y-técnicas-esenciales)
13. [PMBOK vs Metodologías Ágiles](#13-pmbok-vs-metodologías-ágiles)
14. [Errores Comunes en Proyectos de Software](#14-errores-comunes-en-proyectos-de-software)
15. [Glosario](#15-glosario)

---

## 1. ¿Qué es el PMBOK?

El **PMBOK** (*Project Management Body of Knowledge*) es la guía estándar publicada por el **PMI** (Project Management Institute) que reúne las mejores prácticas mundiales para gestionar proyectos.

- Es una **guía de referencia**, no una metodología rígida.
- Se aplica a proyectos de cualquier industria: software, construcción, salud, etc.
- Existe la certificación **PMP** (Project Management Professional) basada en este marco.
- La versión más reciente es la **7.ª edición**, que complementa los grupos de procesos con principios y dominios de desempeño.

### ¿Por qué importa para un ingeniero de software?

Todo desarrollo de software es un proyecto: tiene inicio, fin, entregables, equipo, presupuesto y riesgos. PMBOK provee el vocabulario y los procesos para gestionar todo eso de forma profesional y predecible.

---

## 2. ¿Qué es un Proyecto?

> Un **proyecto** es un esfuerzo temporal que se lleva a cabo para crear un producto, servicio o resultado único.

Características clave:

| Característica | Descripción |
|---|---|
| **Temporal** | Tiene fecha de inicio y fecha de fin definidas |
| **Único** | El resultado es diferente a cualquier cosa anterior |
| **Progresivo** | Se elabora en etapas conforme se conoce más información |
| **Recursos limitados** | Opera bajo restricciones de tiempo, costo y alcance |

### Proyecto vs Operaciones

| Proyecto | Operaciones |
|---|---|
| Temporal, tiene fin | Continuo, sin fecha de cierre |
| Crea algo nuevo | Mantiene lo existente |
| Ejemplo: Construir un sistema | Ejemplo: Operar y mantener ese sistema |

---

## 3. La Triple Restricción

Toda decisión en un proyecto vive en tensión entre tres fuerzas. Cambiar una afecta a las demás.

```
        ALCANCE
           /\
          /  \
         /    \
        /  Cal \
       / idad   \
      /__(centro)\__
   TIEMPO       COSTO
```

### Las tres restricciones

**Alcance** — ¿Qué se va a construir?
- Lista de funcionalidades y entregables
- Define qué **está incluido** y qué **no está incluido**
- Riesgo principal: *scope creep* (el alcance crece sin controlar)

**Tiempo (Cronograma)** — ¿Cuándo se entrega?
- Fecha límite y plan de trabajo hasta llegar ahí
- Riesgo principal: promesas de plazos irreales

**Costo (Presupuesto)** — ¿Cuánto dinero hay?
- Sueldos del equipo, licencias, infraestructura, capacitación
- Riesgo principal: subestimación del esfuerzo real

### La calidad: la variable resultante

La calidad **no se negocia directamente** — es la consecuencia del equilibrio entre las tres restricciones. Cuando hay desequilibrio extremo, la calidad es lo primero que se sacrifica.

### Frase clave

> "Bueno, rápido y barato — elige dos."

### Escenarios comunes en software

| Escenario | Lo que ocurre | Solución PMBOK |
|---|---|---|
| Cliente recorta presupuesto | No alcanza para el equipo completo | Reducir alcance o ampliar tiempo |
| Plazo adelantado | Presión extrema sobre el equipo | Contratar más recursos (aumenta costo) o reducir alcance |
| Scope creep | El cliente pide más sin ajustar nada | Gestión formal de cambios (Control de Cambios) |
| Presupuesto y tiempo fijos | Equipo sobredimensionado o calidad comprometida | Negociar alcance desde el inicio |

---

## 4. Los 5 Grupos de Procesos

Los grupos de procesos representan las fases por las que pasa todo proyecto. No son fases secuenciales estrictas — el **Monitoreo y Control** corre en paralelo con todo.

```
Inicio → Planificación → Ejecución → Cierre
                  ↕            ↕
           Monitoreo y Control (transversal)
```

### Resumen de los 5 grupos

| Grupo | Propósito | Pregunta que responde |
|---|---|---|
| **Inicio** | Da existencia formal al proyecto | ¿Vale la pena hacerlo? ¿Quiénes están involucrados? |
| **Planificación** | Define cómo se va a lograr el objetivo | ¿Cómo lo vamos a hacer? |
| **Ejecución** | Realiza el trabajo del plan | ¿Cómo lo estamos haciendo? |
| **Monitoreo y Control** | Compara avance real vs plan | ¿Vamos bien? ¿Qué hay que corregir? |
| **Cierre** | Formaliza la finalización | ¿Todo entregado y aceptado? |

---

## 5. Las 10 Áreas de Conocimiento

Las áreas de conocimiento responden a la pregunta: **¿qué aspectos del proyecto hay que gestionar?**

Cada área cruza con todos los grupos de procesos.

| # | Área | ¿Qué gestiona? | Herramienta clave |
|---|---|---|---|
| 1 | **Integración** | Coordina todas las demás áreas | Plan para la Dirección del Proyecto |
| 2 | **Alcance** | Qué se incluye y qué no | EDT / WBS |
| 3 | **Cronograma** | El tiempo y las fechas | Diagrama de Gantt, Ruta Crítica |
| 4 | **Costos** | El presupuesto | Línea Base de Costos, EVM |
| 5 | **Calidad** | Estándares del entregable | Métricas de calidad, auditorías |
| 6 | **Recursos** | Equipo y materiales | Matriz RACI, Histograma de recursos |
| 7 | **Comunicaciones** | Flujo de información | Plan de Comunicaciones |
| 8 | **Riesgos** | Amenazas y oportunidades | Matriz de Riesgos, Registro de Riesgos |
| 9 | **Adquisiciones** | Contratos y proveedores | Contratos, SOW |
| 10 | **Interesados** | Stakeholders | Registro de Interesados, Matriz Poder/Interés |

---

## 6. Grupo de Inicio (detalle)

### Propósito
Dar existencia oficial al proyecto y autorizar al gerente a usar recursos. Sin esta fase, el proyecto no existe formalmente.

### Los 2 procesos del Inicio

#### Proceso 1 — Desarrollar el Acta de Constitución del Proyecto

**¿Qué es?**  
El documento que le da vida oficial al proyecto. Es firmado por el **patrocinador (sponsor)**.

**Entradas:**
- Caso de negocio (*Business Case*)
- Enunciado del trabajo (*Statement of Work - SOW*)
- Acuerdos o contratos previos
- Factores ambientales de la empresa

**Herramientas:**
- Juicio de expertos
- Recopilación de datos
- Reuniones con stakeholders clave

**Salida:**
- **Acta de Constitución del Proyecto** (Project Charter)

**Contenido del Acta de Constitución:**

```markdown
## Acta de Constitución — [Nombre del Proyecto]

- **Nombre del proyecto:** Sistema de Facturación Electrónica v1.0
- **Patrocinador:** Carlos Mendoza, Director de TI
- **Gerente de proyecto:** [Por asignar]
- **Fecha de aprobación:** 15/01/2025

### Justificación
La SUNAT exige facturación electrónica a partir de enero 2026.
El sistema actual es manual e incumple la normativa XML requerida.

### Objetivo
Desarrollar e implementar un sistema web de emisión de facturas
electrónicas integrado con SUNAT en 5 meses y con presupuesto
máximo de S/ 85,000.

### Alcance incluye:
- Emisión de facturas, boletas y notas de crédito en XML
- Panel de administración
- Integración con API de SUNAT
- Módulo de reportes básicos

### Alcance NO incluye:
- Integración con ERP actual (es fase 2)
- App móvil
- Módulo de contabilidad completo

### Triple Restricción inicial
| Restricción | Valor |
|---|---|
| Tiempo | 5 meses (entrega: 30 sep 2025) |
| Costo | S/ 85,000 |
| Alcance | Ver sección anterior |

### Riesgos iniciales
- Cambios en la API de SUNAT
- Disponibilidad del equipo técnico del cliente
- Complejidad de casos de facturación especial
```

> **Error común:** No documentar el "NO incluye". Si no está explícito, el cliente puede reclamarlo como incluido más adelante.

---

#### Proceso 2 — Identificar a los Interesados

**¿Qué es?**  
Identificar a todas las personas, grupos u organizaciones que pueden **afectar o ser afectadas** por el proyecto.

**¿Por qué es crítico?**  
Los interesados influirán en decisiones durante todo el proyecto. Algunos pueden resistirse al cambio. Conocerlos temprano permite gestionarlos proactivamente.

**Salida:**
- **Registro de Interesados**

**Ejemplo de Registro de Interesados:**

| Interesado | Rol | Interés | Influencia | Estrategia |
|---|---|---|---|---|
| Carlos Mendoza | Patrocinador | Alto | Alto | Gestionar de cerca |
| Contadores | Usuario final | Alto | Medio | Mantener informados, involucrar en pruebas |
| Área de TI interna | Mantenimiento | Medio | Alto | Consultar en decisiones técnicas |
| SUNAT | Ente regulador | Bajo | Alto | Monitorear cambios normativos |
| Proveedor hosting | Proveedor externo | Bajo | Bajo | Monitorear |

**Clasificación Poder / Interés:**

```
Alto poder  │ Gestionar de cerca  │  Mantener satisfechos
            │  (patrocinador)     │  (alta gerencia)
────────────┼─────────────────────┼──────────────────────
Bajo poder  │ Monitorear          │  Mantener informados
            │  (proveedores)      │  (usuarios finales)
            └─────────────────────┴──────────────────────
                  Bajo interés         Alto interés
```

---

## 7. Grupo de Planificación (detalle)

### Propósito
Definir exactamente **cómo** se va a lograr el objetivo del proyecto. Es el grupo más extenso — contiene 24 procesos.

> "Un plan bueno previene el caos en la ejecución."

### Documentos clave producidos

#### Plan para la Dirección del Proyecto
El documento maestro que integra todos los planes subsidiarios:
- Plan de gestión del alcance
- Plan de gestión del cronograma
- Plan de gestión de costos
- Plan de gestión de calidad
- Plan de gestión de recursos
- Plan de gestión de comunicaciones
- Plan de gestión de riesgos
- Plan de gestión de adquisiciones
- Plan de gestión de interesados

#### EDT — Estructura de Desglose del Trabajo (WBS)

Descompone todo el trabajo del proyecto en componentes manejables. Es jerárquica y orientada a entregables.

**Ejemplo para un sistema de e-commerce:**

```
Sistema E-commerce
├── 1. Gestión del Proyecto
│   ├── 1.1 Acta de constitución
│   ├── 1.2 Plan del proyecto
│   └── 1.3 Informes de seguimiento
├── 2. Diseño
│   ├── 2.1 Wireframes
│   ├── 2.2 Diseño UI/UX
│   └── 2.3 Prototipos aprobados
├── 3. Desarrollo Backend
│   ├── 3.1 API de productos
│   ├── 3.2 API de pedidos
│   └── 3.3 Integración pasarela de pago
├── 4. Desarrollo Frontend
│   ├── 4.1 Catálogo de productos
│   ├── 4.2 Carrito de compras
│   └── 4.3 Panel de administración
├── 5. Pruebas
│   ├── 5.1 Pruebas unitarias
│   ├── 5.2 Pruebas de integración
│   └── 5.3 Pruebas de aceptación del usuario (UAT)
└── 6. Despliegue
    ├── 6.1 Configuración de infraestructura
    ├── 6.2 Migración de datos
    └── 6.3 Capacitación de usuarios
```

> **Regla del 100%:** La EDT debe capturar el 100% del trabajo. Nada más, nada menos.

#### Cronograma del Proyecto

Construido a partir de la EDT, incluye:
- Secuenciación de actividades
- Estimación de duraciones
- Asignación de recursos
- **Ruta Crítica (CPM):** La secuencia de actividades que determina la duración mínima del proyecto. Cualquier retraso en la ruta crítica retrasa todo el proyecto.

```
Diseño (5d) → Backend (15d) → Integración (5d) → Pruebas (7d) → Deploy (2d)
              ← ─ ─ ─ ─ ─ ─ RUTA CRÍTICA: 34 días ─ ─ ─ ─ ─ ─ →
```

#### Registro de Riesgos

| Riesgo | Probabilidad | Impacto | Nivel | Respuesta |
|---|---|---|---|---|
| Cambio de requisitos en etapa tardía | Alta | Alto | Crítico | Gestión formal de cambios, freezing de requisitos |
| Renuncia de desarrollador clave | Media | Alto | Alto | Plan de contingencia, documentación del conocimiento |
| Falla en integración con API externa | Media | Medio | Medio | Spike técnico temprano, proveedor alternativo |
| Demora en aprobaciones del cliente | Alta | Medio | Alto | Hitos claros, fechas límite de respuesta en contrato |

**Estrategias de respuesta a riesgos:**

| Estrategia | Cuándo usarla | Ejemplo |
|---|---|---|
| **Evitar** | El riesgo es crítico e inaceptable | Cambiar tecnología con vulnerabilidad conocida |
| **Transferir** | Otra parte puede manejarlo mejor | Contratar seguro, subcontratar componente riesgoso |
| **Mitigar** | Reducir probabilidad o impacto | Capacitar al equipo, hacer pruebas tempranas |
| **Aceptar** | El costo de la respuesta supera el del riesgo | Documentar y tener plan de contingencia |

---

## 8. Grupo de Ejecución (detalle)

### Propósito
El equipo realiza el trabajo definido en el plan. El gerente de proyecto coordina personas, gestiona conflictos y asegura que el trabajo avance.

### Procesos principales

**Dirigir y gestionar el trabajo del proyecto**
- Coordinar las actividades del equipo
- Implementar cambios aprobados
- Recopilar datos de desempeño

**Gestionar el conocimiento del proyecto**
- Documentar lecciones aprendidas durante la ejecución
- Compartir buenas prácticas entre equipos

**Gestionar la calidad**
- Auditorías de calidad
- Asegurar que los procesos se siguen correctamente

**Adquirir recursos**
- Contratar o asignar miembros del equipo
- Obtener equipamiento, licencias, infraestructura

**Desarrollar al equipo**
- Capacitaciones
- Resolución de conflictos
- Fomentar la colaboración

**Gestionar las comunicaciones**
- Reuniones de seguimiento (*stand-ups*, *sprint reviews*)
- Informes de estado
- Gestión de expectativas de stakeholders

### Rol del Gerente de Proyecto en la Ejecución

```
Gerente de Proyecto
        │
        ├── Coordina → Equipo de desarrollo
        ├── Reporta → Patrocinador / Stakeholders
        ├── Gestiona → Cambios al alcance
        ├── Resuelve → Conflictos y bloqueos
        └── Controla → Avance vs Plan
```

---

## 9. Grupo de Monitoreo y Control (detalle)

### Propósito
Comparar el **rendimiento real** vs el **plan** y tomar acciones correctivas. Corre en paralelo con todo el proyecto desde el inicio hasta el cierre.

### Proceso central: Controlar el trabajo

Se mide continuamente:
- ¿Las tareas se completan en el tiempo estimado?
- ¿El gasto real coincide con el presupuesto?
- ¿La calidad de los entregables cumple los estándares?
- ¿Los riesgos se están materializando?

### Gestión del Valor Ganado (EVM)

Técnica cuantitativa para medir el desempeño del proyecto objetivamente.

**Los tres valores base:**

| Sigla | Nombre | Qué mide |
|---|---|---|
| **PV** | Valor Planificado | ¿Cuánto trabajo debería estar hecho hoy según el plan? |
| **EV** | Valor Ganado | ¿Cuánto trabajo está realmente hecho (en términos de presupuesto)? |
| **AC** | Costo Real | ¿Cuánto dinero se ha gastado realmente? |

**Índices clave:**

```
SPI (Índice de Desempeño del Cronograma) = EV / PV
  SPI > 1.0 → Adelantado
  SPI = 1.0 → En tiempo
  SPI < 1.0 → Retrasado

CPI (Índice de Desempeño del Costo) = EV / AC
  CPI > 1.0 → Por debajo del presupuesto
  CPI = 1.0 → En presupuesto
  CPI < 1.0 → Sobre el presupuesto
```

**Ejemplo:**

```
Proyecto de 4 meses, presupuesto total: S/ 40,000
Al final del mes 2:

PV = S/ 20,000  (debería estar 50% completado)
EV = S/ 16,000  (solo está 40% completado)
AC = S/ 18,000  (se ha gastado más de lo que se ha logrado)

SPI = 16,000 / 20,000 = 0.80  → Retrasado (solo 80% de lo planeado completado)
CPI = 16,000 / 18,000 = 0.89  → Sobre presupuesto
```

### Control Integrado de Cambios

Todo cambio al proyecto (alcance, tiempo, costo) debe pasar por un proceso formal:

```
Solicitud de Cambio
       ↓
Evaluación de impacto (en triple restricción)
       ↓
¿Aprobado por el Comité de Cambios?
       ↓              ↓
      Sí             No
       ↓              ↓
Actualizar plan   Documentar rechazo
       ↓
Comunicar al equipo
```

> **Regla de oro:** Ningún cambio al alcance, tiempo o costo puede implementarse sin aprobación formal. Esto evita el scope creep y los proyectos "eternos".

---

## 10. Grupo de Cierre (detalle)

### Propósito
Finalizar formalmente el proyecto o fase, entregar los resultados y liberar los recursos.

### Los 2 procesos del Cierre

#### Proceso 1 — Cerrar el proyecto o fase

Actividades:
- Verificar que todos los entregables estén completos y aceptados
- Obtener la **aceptación formal** del cliente (firmada)
- Liberar al equipo y cerrar contratos
- Cerrar presupuesto
- Archivar toda la documentación del proyecto

#### Proceso 2 — Cerrar las adquisiciones

- Verificar que todos los proveedores cumplieron sus contratos
- Realizar el pago final a proveedores
- Cerrar formalmente cada contrato

### Documento clave: Lecciones Aprendidas

El documento más valioso del cierre — y el más ignorado. Documenta qué salió bien, qué salió mal y cómo mejorar en futuros proyectos.

**Estructura recomendada:**

```markdown
## Lecciones Aprendidas — [Nombre del Proyecto]

### Lo que funcionó bien
- La revisión semanal de riesgos detectó 3 problemas antes de que ocurrieran
- El uso de Git con ramas por feature evitó conflictos de código
- Las demos quincenales al cliente mantuvieron las expectativas alineadas

### Lo que no funcionó
- El alcance no fue suficientemente detallado al inicio → causó 2 semanas de retrabajo
- No se identificó al área legal como interesada → requirió cambios tardíos por compliance

### Recomendaciones para futuros proyectos
- Involucrar al área legal desde el inicio en proyectos con datos personales
- Hacer un spike técnico de 3 días antes de comprometer integración con APIs externas
- Establecer un "freeze" de requisitos 4 semanas antes de la fecha de entrega
```

---

## 11. Documentos Clave del PMBOK

| Documento | Grupo | Propósito |
|---|---|---|
| Acta de Constitución | Inicio | Da existencia oficial al proyecto |
| Registro de Interesados | Inicio | Lista a todos los stakeholders con su análisis |
| Plan para la Dirección del Proyecto | Planificación | Plan maestro que integra todos los planes |
| EDT / WBS | Planificación | Desglose jerárquico de todo el trabajo |
| Cronograma | Planificación | Cuándo se hace cada cosa |
| Registro de Riesgos | Planificación | Lista de riesgos con su análisis y respuesta |
| Informes de Desempeño | Monitoreo | Estado del proyecto vs plan |
| Solicitudes de Cambio | Monitoreo | Registro formal de cambios solicitados |
| Acta de Aceptación | Cierre | Firma del cliente aceptando los entregables |
| Lecciones Aprendidas | Cierre | Aprendizajes para futuros proyectos |

---

## 12. Herramientas y Técnicas Esenciales

### Juicio de Expertos
Consultar a personas con experiencia relevante para estimar, evaluar riesgos o tomar decisiones técnicas.

### Diagrama de Gantt
Representación visual del cronograma — muestra actividades contra el tiempo.

```
Actividad          | Sem1 | Sem2 | Sem3 | Sem4 | Sem5 | Sem6 |
Diseño UI          | ████ | ████ |      |      |      |      |
Desarrollo backend |      | ████ | ████ | ████ |      |      |
Desarrollo frontend|      |      | ████ | ████ | ████ |      |
Pruebas            |      |      |      |      | ████ | ████ |
Despliegue         |      |      |      |      |      | ████ |
```

### Método de Ruta Crítica (CPM)
Identifica la secuencia de tareas que determina la duración mínima del proyecto. Las tareas en la ruta crítica tienen holgura = 0.

### Análisis FODA del Proyecto
Evalúa Fortalezas, Oportunidades, Debilidades y Amenazas antes de planificar.

### Matriz RACI
Define responsabilidades por actividad:

| Actividad | Dev Frontend | Dev Backend | QA | PM |
|---|---|---|---|---|
| Diseño de API | C | R | I | A |
| Desarrollo de módulo | R | R | I | A |
| Pruebas de integración | C | C | R | A |
| Entrega al cliente | I | I | C | R |

- **R** = Responsible (hace el trabajo)
- **A** = Accountable (responde por el resultado)
- **C** = Consulted (se le consulta)
- **I** = Informed (se le informa)

### Reuniones de Proyecto

| Tipo | Frecuencia | Participantes | Duración |
|---|---|---|---|
| Kick-off | Una vez | Todo el equipo + stakeholders | 2-4 horas |
| Stand-up / Daily | Diaria | Equipo técnico | 15 min |
| Revisión de estado | Semanal | PM + líderes técnicos | 1 hora |
| Revisión de fase | Por hito | PM + sponsor | 1-2 horas |
| Retrospectiva | Por sprint/fase | Equipo técnico | 1 hora |

---

## 13. PMBOK vs Metodologías Ágiles

PMBOK y las metodologías ágiles (Scrum, Kanban, SAFe) no son excluyentes. El PMI mismo publicó la **Guía Ágil** como complemento al PMBOK.

| Aspecto | PMBOK (predictivo) | Ágil (adaptativo) |
|---|---|---|
| Planificación | Detallada al inicio | Iterativa y evolutiva |
| Cambios | Proceso formal de control | Bienvenidos en cualquier momento |
| Entregables | Al final del proyecto | Cada sprint/iteración |
| Documentación | Extensa | Mínima necesaria |
| Ideal para | Proyectos con requisitos estables | Proyectos con requisitos cambiantes |
| Ejemplo | Migración de base de datos | Desarrollo de producto nuevo |

### Enfoque híbrido (lo más común en la práctica)

```
Inicio y Planificación   →  PMBOK (Acta, WBS, presupuesto)
Ejecución                →  Ágil (Sprints, Scrum, Kanban)
Monitoreo                →  PMBOK (EVM, informes) + Ágil (velocity, burndown)
Cierre                   →  PMBOK (acta de aceptación, lecciones aprendidas)
```

---

## 14. Errores Comunes en Proyectos de Software

### 1. Saltarse el Grupo de Inicio
**Síntoma:** El equipo empieza a codear sin Acta de Constitución ni stakeholders identificados.  
**Consecuencia:** Semanas después aparecen conflictos sobre qué estaba incluido y quién tiene autoridad.  
**Solución:** Dedicar siempre al menos 1-2 días a formalizar el inicio.

### 2. Scope Creep sin control
**Síntoma:** El cliente va agregando "pequeñas" funcionalidades sin proceso formal.  
**Consecuencia:** El proyecto nunca termina o se entrega tarde y sobre presupuesto.  
**Solución:** Todo cambio pasa por el Control Integrado de Cambios, sin excepciones.

### 3. No identificar a todos los interesados
**Síntoma:** A mitad del proyecto aparece el área legal, seguridad o auditoría con requerimientos no considerados.  
**Consecuencia:** Retrabajos costosos y retrasos.  
**Solución:** Hacer un taller de identificación de stakeholders al inicio, incluyendo áreas de soporte.

### 4. Estimaciones optimistas
**Síntoma:** El equipo estima sin considerar interrupciones, bugs, reuniones, y aprendizaje.  
**Consecuencia:** Retrasos crónicos, equipo quemado.  
**Solución:** Usar técnicas como Planning Poker, estimación por analogía, o aplicar factor de contingencia del 20-30%.

### 5. No documentar lecciones aprendidas
**Síntoma:** El equipo comete los mismos errores proyecto tras proyecto.  
**Consecuencia:** Nunca hay mejora organizacional.  
**Solución:** Reservar tiempo formal al cierre para la retrospectiva y archivar el documento.

---

## 15. Glosario

| Término | Definición |
|---|---|
| **PMBOK** | Project Management Body of Knowledge — guía de mejores prácticas del PMI |
| **PMI** | Project Management Institute — organización que publica el PMBOK |
| **PMP** | Project Management Professional — certificación del PMI |
| **PM / GP** | Project Manager / Gerente de Proyecto |
| **Sponsor / Patrocinador** | Ejecutivo que apoya y financia el proyecto |
| **Stakeholder / Interesado** | Persona afectada o que puede afectar al proyecto |
| **Acta de Constitución** | Documento que da existencia oficial al proyecto |
| **EDT / WBS** | Estructura de Desglose del Trabajo — descomposición jerárquica del trabajo |
| **Ruta Crítica (CPM)** | Secuencia de actividades que determina la duración mínima del proyecto |
| **EVM** | Earned Value Management — técnica de medición de desempeño |
| **PV** | Planned Value — valor del trabajo planificado a una fecha |
| **EV** | Earned Value — valor del trabajo realmente completado |
| **AC** | Actual Cost — costo real incurrido |
| **SPI** | Schedule Performance Index — índice de desempeño del cronograma |
| **CPI** | Cost Performance Index — índice de desempeño del costo |
| **Scope Creep** | Crecimiento no controlado del alcance durante el proyecto |
| **Holgura** | Tiempo disponible para retrasar una actividad sin afectar la fecha final |
| **Línea Base** | Plan aprobado contra el cual se mide el desempeño |
| **Entregable** | Producto, resultado o capacidad única y verificable producida por el proyecto |
| **Kick-off** | Reunión de arranque que marca el inicio formal de la ejecución |
| **UAT** | User Acceptance Testing — pruebas de aceptación del usuario |
| **SOW** | Statement of Work — enunciado del trabajo, describe los servicios a contratar |
| **RACI** | Responsible, Accountable, Consulted, Informed — matriz de responsabilidades |
| **Freeze de requisitos** | Punto acordado a partir del cual los requisitos no cambian |
| **Contingencia** | Reserva de tiempo o costo para responder a riesgos identificados |
| **Reserva de gestión** | Reserva adicional para riesgos desconocidos (imprevistos) |

---

## Referencias

- PMI. (2021). *A Guide to the Project Management Body of Knowledge (PMBOK® Guide) — Seventh Edition*. Project Management Institute.
- PMI. (2021). *Agile Practice Guide*. Project Management Institute.
- Sitio oficial PMI: [https://www.pmi.org](https://www.pmi.org)

---

*Documento generado como referencia de estudio para Ingeniería de Software.*  
*Última actualización: 2025*
