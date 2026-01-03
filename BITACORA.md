# BITÁCORA DEL PROYECTO: TAXI CONTROL PRO
## Sistema de Administración de Taxis

**Fecha de inicio:** 2 de enero de 2026
**Estado:** En planificación

---

## ÍNDICE
1. [Descripción del Proyecto](#1-descripción-del-proyecto)
2. [Historias de Usuario](#2-historias-de-usuario)
3. [Estructura de Categorías](#3-estructura-de-categorías)
4. [Flujograma del Proceso](#4-flujograma-del-proceso)
5. [Estructura de Base de Datos](#5-estructura-de-base-de-datos)
6. [Diagramas de Flujo del Sistema](#6-diagramas-de-flujo-del-sistema)
7. [Próximos Pasos](#7-próximos-pasos)

---

## 1. DESCRIPCIÓN DEL PROYECTO

### Objetivo
Crear una aplicación que facilite la administración de taxis, permitiendo:
- Visualizar ingresos en tiempo real
- Controlar gastos operativos
- Gestionar costos fijos
- Panel de administrador con información actualizada

### Actores del Sistema
- **Administrador:** Ve toda la información, gestiona taxis y conductores
- **Conductor:** Registra carreras y gastos

---

## 2. HISTORIAS DE USUARIO

### HU-01: Ver dashboard en tiempo real
```
Como administrador de taxis,
quiero ver un panel con la información actualizada en tiempo real,
para tomar decisiones rápidas sobre mi negocio.
```

### HU-02: Consultar ingresos
```
Como administrador de taxis,
quiero ver los ingresos generados por cada taxi y en total,
para conocer la rentabilidad de mi flota.
```

### HU-03: Consultar gastos
```
Como administrador de taxis,
quiero ver los gastos operativos (combustible, mantenimiento, etc.),
para controlar en qué se está gastando el dinero.
```

### HU-04: Consultar costos
```
Como administrador de taxis,
quiero ver los costos fijos (seguros, impuestos, etc.),
para tener claridad sobre mis obligaciones financieras.
```

### Posibles historias futuras
| Funcionalidad | Historia potencial |
|---------------|-------------------|
| Conductores registrados | Gestión de conductores |
| Registro de viajes | Registro de carreras/viajes |
| Reportes por período | Generación de reportes |
| App para conductores | Rol de conductor |
| Alertas de mantenimiento | Notificaciones automáticas |

---

## 3. ESTRUCTURA DE CATEGORÍAS

### INGRESOS (Dinero que entra)
```
INGRESOS
├── Carreras/Viajes
│   ├── Fecha y hora
│   ├── Taxi (placa)
│   ├── Conductor
│   ├── Origen → Destino
│   └── Monto cobrado
│
└── Otros ingresos
    ├── Publicidad en el taxi
    └── Bonificaciones
```

### GASTOS (Dinero variable que sale)
```
GASTOS
├── Combustible
│   ├── Fecha
│   ├── Taxi
│   ├── Litros/Galones
│   └── Monto
│
├── Mantenimiento
│   ├── Tipo (aceite, frenos, llantas...)
│   ├── Taxi
│   └── Monto
│
└── Otros gastos
    ├── Lavado
    ├── Parqueadero
    └── Multas
```

### COSTOS (Gastos fijos periódicos)
```
COSTOS
├── Seguros
│   ├── Taxi
│   ├── Vigencia
│   └── Monto mensual/anual
│
├── Impuestos
│   ├── Tipo
│   └── Monto
│
└── Otros costos fijos
    ├── Cuota del vehículo
    ├── Tarjeta de operación
    └── Tecnomecánica
```

---

## 4. FLUJOGRAMA DEL PROCESO

### Flujo General de Carga de Información

```
┌──────────────────────────────────────────────────────────────────┐
│                         INICIO                                   │
└──────────────────────────────────────────────────────────────────┘
                              │
                              ▼
                    ┌─────────────────┐
                    │ Usuario inicia  │
                    │    sesión       │
                    └─────────────────┘
                              │
                              ▼
                    ┌─────────────────┐
                    │ Selecciona qué  │
                    │ quiere registrar│
                    └─────────────────┘
                              │
          ┌───────────────────┼───────────────────┐
          ▼                   ▼                   ▼
   ┌─────────────┐     ┌─────────────┐     ┌─────────────┐
   │  INGRESO    │     │   GASTO     │     │   COSTO     │
   └─────────────┘     └─────────────┘     └─────────────┘
          │                   │                   │
          ▼                   ▼                   ▼
   ┌─────────────┐     ┌─────────────┐     ┌─────────────┐
   │ Selecciona  │     │ Selecciona  │     │ Selecciona  │
   │ tipo:       │     │ tipo:       │     │ tipo:       │
   │ - Carrera   │     │ - Combustible│    │ - Seguro    │
   │ - Otro      │     │ - Mantenim. │     │ - Impuesto  │
   └─────────────┘     │ - Otro      │     │ - Otro      │
          │            └─────────────┘     └─────────────┘
          │                   │                   │
          ▼                   ▼                   ▼
   ┌─────────────┐     ┌─────────────┐     ┌─────────────┐
   │ Selecciona  │     │ Selecciona  │     │ Selecciona  │
   │ Taxi/Placa  │     │ Taxi/Placa  │     │ Taxi/Placa  │
   └─────────────┘     └─────────────┘     └─────────────┘
          │                   │                   │
          ▼                   ▼                   ▼
   ┌─────────────┐     ┌─────────────┐     ┌─────────────┐
   │ Ingresa     │     │ Ingresa     │     │ Ingresa     │
   │ detalles:   │     │ detalles:   │     │ detalles:   │
   │ - Monto     │     │ - Monto     │     │ - Monto     │
   │ - Fecha     │     │ - Fecha     │     │ - Vigencia  │
   │ - Notas     │     │ - Notas     │     │ - Notas     │
   └─────────────┘     └─────────────┘     └─────────────┘
          │                   │                   │
          └───────────────────┼───────────────────┘
                              ▼
                    ┌─────────────────┐
                    │    Guardar      │
                    │   en sistema    │
                    └─────────────────┘
                              │
                              ▼
                    ┌─────────────────┐
                    │   Dashboard se  │
                    │   actualiza en  │
                    │   tiempo real   │
                    └─────────────────┘
```

### Resumen del Flujo

| Paso | Acción |
|------|--------|
| 1 | Iniciar sesión |
| 2 | Elegir categoría (Ingreso/Gasto/Costo) |
| 3 | Elegir tipo específico |
| 4 | Seleccionar taxi asociado |
| 5 | Llenar formulario con detalles |
| 6 | Guardar registro |
| 7 | Ver reflejado en dashboard |

---

## 5. ESTRUCTURA DE BASE DE DATOS

### Diagrama de Entidades

```
     ┌──────────┐       ┌──────────┐       ┌──────────┐
     │ USUARIOS │       │  TAXIS   │       │CATEGORÍAS│
     └──────────┘       └──────────┘       └──────────┘
           │                  │                  │
           │    ┌─────────────┼─────────────┐    │
           │    │             │             │    │
           ▼    ▼             ▼             ▼    ▼
     ┌──────────┐       ┌──────────┐       ┌──────────┐
     │ INGRESOS │       │  GASTOS  │       │  COSTOS  │
     └──────────┘       └──────────┘       └──────────┘
```

### Tabla: USUARIOS
```sql
usuarios
├── id                 (INT, PK, Auto)
├── nombre             (VARCHAR 100)
├── email              (VARCHAR 100, único)
├── password           (VARCHAR 255, encriptado)
├── telefono           (VARCHAR 20)
├── rol                (ENUM: 'administrador', 'conductor')
├── estado             (ENUM: 'activo', 'inactivo')
├── fecha_creacion     (DATETIME)
└── fecha_actualizacion (DATETIME)
```

### Tabla: TAXIS
```sql
taxis
├── id                 (INT, PK, Auto)
├── placa              (VARCHAR 10, único)
├── marca              (VARCHAR 50)
├── modelo             (VARCHAR 50)
├── año                (INT)
├── color              (VARCHAR 30)
├── conductor_id       (INT, FK → usuarios.id, nullable)
├── estado             (ENUM: 'disponible', 'en_servicio', 'mantenimiento')
├── fecha_creacion     (DATETIME)
└── fecha_actualizacion (DATETIME)
```

### Tabla: CATEGORIAS
```sql
categorias
├── id                 (INT, PK, Auto)
├── nombre             (VARCHAR 50)
├── tipo               (ENUM: 'ingreso', 'gasto', 'costo')
└── descripcion        (VARCHAR 255)
```

**Datos precargados:**
| id | nombre | tipo | descripcion |
|----|--------|------|-------------|
| 1 | Carrera | ingreso | Ingreso por viaje realizado |
| 2 | Publicidad | ingreso | Ingreso por publicidad en taxi |
| 3 | Combustible | gasto | Gasto en gasolina/diesel |
| 4 | Mantenimiento | gasto | Reparaciones y servicios |
| 5 | Lavado | gasto | Limpieza del vehículo |
| 6 | Seguro | costo | Póliza de seguro |
| 7 | Impuesto | costo | Impuestos vehiculares |
| 8 | Tarjeta operación | costo | Documentos legales |

### Tabla: INGRESOS
```sql
ingresos
├── id                 (INT, PK, Auto)
├── taxi_id            (INT, FK → taxis.id)
├── conductor_id       (INT, FK → usuarios.id)
├── categoria_id       (INT, FK → categorias.id)
├── monto              (DECIMAL 10,2)
├── fecha              (DATE)
├── hora               (TIME)
├── origen             (VARCHAR 255, nullable)
├── destino            (VARCHAR 255, nullable)
├── notas              (TEXT, nullable)
├── fecha_creacion     (DATETIME)
└── creado_por         (INT, FK → usuarios.id)
```

### Tabla: GASTOS
```sql
gastos
├── id                 (INT, PK, Auto)
├── taxi_id            (INT, FK → taxis.id)
├── conductor_id       (INT, FK → usuarios.id)
├── categoria_id       (INT, FK → categorias.id)
├── monto              (DECIMAL 10,2)
├── fecha              (DATE)
├── descripcion        (VARCHAR 255)
├── comprobante_url    (VARCHAR 255, nullable)
├── notas              (TEXT, nullable)
├── fecha_creacion     (DATETIME)
└── creado_por         (INT, FK → usuarios.id)
```

### Tabla: COSTOS
```sql
costos
├── id                 (INT, PK, Auto)
├── taxi_id            (INT, FK → taxis.id)
├── categoria_id       (INT, FK → categorias.id)
├── monto              (DECIMAL 10,2)
├── fecha_inicio       (DATE)
├── fecha_vencimiento  (DATE)
├── periodicidad       (ENUM: 'mensual', 'trimestral', 'anual')
├── notas              (TEXT, nullable)
├── fecha_creacion     (DATETIME)
└── creado_por         (INT, FK → usuarios.id)
```

### Diagrama de Relaciones (ER)

```
┌─────────────────┐
│    USUARIOS     │
│─────────────────│
│ PK: id          │
│    nombre       │
│    email        │
│    rol          │◄─────────────────────────────────────┐
└────────┬────────┘                                      │
         │                                               │
         │ 1:N (un conductor maneja un taxi)             │
         ▼                                               │
┌─────────────────┐                                      │
│     TAXIS       │                                      │
│─────────────────│                                      │
│ PK: id          │                                      │
│    placa        │                                      │
│ FK: conductor_id│──────────────────────────────────────┤
└────────┬────────┘                                      │
         │                                               │
         │ 1:N (un taxi tiene muchos registros)          │
         │                                               │
    ┌────┴────┬─────────────┐                            │
    ▼         ▼             ▼                            │
┌────────┐ ┌────────┐ ┌────────┐      ┌────────────┐     │
│INGRESOS│ │ GASTOS │ │ COSTOS │      │ CATEGORIAS │     │
│────────│ │────────│ │────────│      │────────────│     │
│ PK: id │ │ PK: id │ │ PK: id │      │ PK: id     │     │
│FK:taxi │ │FK:taxi │ │FK:taxi │      │    nombre  │     │
│FK:cond │ │FK:cond │ │FK:categ│◄────▶│    tipo    │     │
│FK:categ│ │FK:categ│ │  monto │      └────────────┘     │
│  monto │ │  monto │ │        │                         │
│FK:cread│─│FK:cread│─│FK:cread│─────────────────────────┘
└────────┘ └────────┘ └────────┘
```

---

## 6. DIAGRAMAS DE FLUJO DEL SISTEMA

### 6.1 Flujo General del Sistema

```
╔═══════════════════════════════════════════════════════════════════════════════╗
║                        SISTEMA DE ADMINISTRACIÓN DE TAXIS                      ║
║                              "TaxiControl Pro"                                 ║
╚═══════════════════════════════════════════════════════════════════════════════╝

                                    ┌─────────┐
                                    │ INICIO  │
                                    └────┬────┘
                                         │
                                         ▼
                              ┌─────────────────────┐
                              │   Abrir Aplicación  │
                              └──────────┬──────────┘
                                         │
                                         ▼
                              ┌─────────────────────┐
                              │   Iniciar Sesión    │
                              │  ┌───────────────┐  │
                              │  │ Email:        │  │
                              │  │ Contraseña:   │  │
                              │  └───────────────┘  │
                              └──────────┬──────────┘
                                         │
                                         ▼
                              ┌─────────────────────┐
                              │ ¿Credenciales       │
                              │    válidas?         │
                              └──────────┬──────────┘
                                         │
                        ┌────────────────┼────────────────┐
                        │ NO             │                │ SÍ
                        ▼                │                ▼
              ┌──────────────────┐       │      ┌──────────────────┐
              │  Mostrar error   │       │      │  Identificar ROL │
              │  "Credenciales   │       │      └────────┬─────────┘
              │   incorrectas"   │       │               │
              └────────┬─────────┘       │    ┌──────────┴──────────┐
                       │                 │    │                     │
                       └─────────────────┘    ▼                     ▼
                                    ┌─────────────────┐   ┌─────────────────┐
                                    │  ADMINISTRADOR  │   │    CONDUCTOR    │
                                    └────────┬────────┘   └────────┬────────┘
                                             │                     │
                                             ▼                     ▼
                                    ┌─────────────────┐   ┌─────────────────┐
                                    │   DASHBOARD     │   │  PANEL CONDUCTOR│
                                    │   PRINCIPAL     │   │                 │
                                    └─────────────────┘   └─────────────────┘
```

### 6.2 Panel del Administrador

```
╔═══════════════════════════════════════════════════════════════════════════════╗
║                          PANEL DEL ADMINISTRADOR                               ║
╚═══════════════════════════════════════════════════════════════════════════════╝

                              ┌─────────────────────┐
                              │     DASHBOARD       │
                              │   (Tiempo Real)     │
                              │  ┌───────────────┐  │
                              │  │ $ Ingresos    │  │
                              │  │ $ Gastos      │  │
                              │  │ $ Costos      │  │
                              │  │ = Balance     │  │
                              │  └───────────────┘  │
                              └──────────┬──────────┘
                                         │
                                         ▼
        ┌────────────────────────────────────────────────────────────┐
        │                    MENÚ PRINCIPAL                          │
        └────────────────────────────────────────────────────────────┘
                                         │
         ┌───────────┬───────────┬───────┴───────┬───────────┬───────────┐
         ▼           ▼           ▼               ▼           ▼           ▼
    ┌─────────┐ ┌─────────┐ ┌─────────┐    ┌─────────┐ ┌─────────┐ ┌─────────┐
    │ Gestión │ │ Gestión │ │ Gestión │    │ Gestión │ │ Gestión │ │ Reportes│
    │ Taxis   │ │Conducto-│ │Ingresos │    │ Gastos  │ │ Costos  │ │         │
    │         │ │  res    │ │         │    │         │ │         │ │         │
    └────┬────┘ └────┬────┘ └────┬────┘    └────┬────┘ └────┬────┘ └────┬────┘
         │           │           │               │           │           │
         ▼           ▼           ▼               ▼           ▼           ▼
    ┌─────────┐ ┌─────────┐ ┌─────────┐    ┌─────────┐ ┌─────────┐ ┌─────────┐
    │• Agregar│ │• Agregar│ │• Ver    │    │• Ver    │ │• Ver    │ │• Por    │
    │• Editar │ │• Editar │ │• Filtrar│    │• Filtrar│ │• Filtrar│ │  fecha  │
    │• Asignar│ │• Activar│ │• Exportar    │• Exportar    │• Agregar│ │• Por    │
    │  conduc.│ │• Desact.│ │         │    │         │ │• Alertas│ │  taxi   │
    │• Estado │ │         │ │         │    │         │ │  vencim.│ │• Por    │
    └─────────┘ └─────────┘ └─────────┘    └─────────┘ └─────────┘ │  conduct│
                                                                   │• Exportar
                                                                   └─────────┘
```

### 6.3 Panel del Conductor

```
╔═══════════════════════════════════════════════════════════════════════════════╗
║                            PANEL DEL CONDUCTOR                                 ║
╚═══════════════════════════════════════════════════════════════════════════════╝

                              ┌─────────────────────┐
                              │   PANEL CONDUCTOR   │
                              │  ┌───────────────┐  │
                              │  │ Taxi: ABC-123 │  │
                              │  │ Hoy: $125.000 │  │
                              │  └───────────────┘  │
                              └──────────┬──────────┘
                                         │
                                         ▼
        ┌────────────────────────────────────────────────────────────┐
        │                    OPCIONES DISPONIBLES                    │
        └────────────────────────────────────────────────────────────┘
                                         │
              ┌──────────────────────────┼──────────────────────────┐
              ▼                          ▼                          ▼
       ┌─────────────┐           ┌─────────────┐           ┌─────────────┐
       │  REGISTRAR  │           │  REGISTRAR  │           │ MIS REGISTROS│
       │   CARRERA   │           │    GASTO    │           │    (Ver)    │
       └──────┬──────┘           └──────┬──────┘           └──────┬──────┘
              │                         │                         │
              ▼                         ▼                         ▼
       ┌─────────────┐           ┌─────────────┐           ┌─────────────┐
       │ Formulario: │           │ Formulario: │           │ • Carreras  │
       │ • Monto ($) │           │ • Tipo gasto│           │   del día   │
       │ • Origen    │           │ • Monto ($) │           │ • Gastos    │
       │ • Destino   │           │ • Descripción           │   del día   │
       │ • Notas     │           │ • Foto recibo           │ • Historial │
       └──────┬──────┘           └──────┬──────┘           └─────────────┘
              │                         │
              ▼                         ▼
       ┌─────────────┐           ┌─────────────┐
       │  ¿Datos     │           │  ¿Datos     │
       │  válidos?   │           │  válidos?   │
       └──────┬──────┘           └──────┬──────┘
              │                         │
      ┌───────┴───────┐         ┌───────┴───────┐
      │ NO            │ SÍ      │ NO            │ SÍ
      ▼               ▼         ▼               ▼
┌──────────┐   ┌──────────┐ ┌──────────┐  ┌──────────┐
│ Mostrar  │   │ Guardar  │ │ Mostrar  │  │ Guardar  │
│ errores  │   │ en BD    │ │ errores  │  │ en BD    │
└──────────┘   └────┬─────┘ └──────────┘  └────┬─────┘
                    │                          │
                    ▼                          ▼
              ┌──────────┐              ┌──────────┐
              │ ✓ Carrera│              │ ✓ Gasto  │
              │ registrada              │ registrado
              └────┬─────┘              └────┬─────┘
                   │                         │
                   └────────────┬────────────┘
                                ▼
                    ┌───────────────────────┐
                    │  Dashboard Admin se   │
                    │  actualiza en tiempo  │
                    │        real           │
                    └───────────────────────┘
```

### 6.4 Flujo Detallado: Registrar Carrera

```
╔═══════════════════════════════════════════════════════════════════════════════╗
║                     FLUJO DETALLADO: REGISTRAR CARRERA                         ║
╚═══════════════════════════════════════════════════════════════════════════════╝

    CONDUCTOR                      APLICACIÓN                     BASE DE DATOS
        │                              │                               │
        │  ┌─────────────────────┐     │                               │
        │  │ Presiona "Nueva     │     │                               │
        ├──│ Carrera"            │────►│                               │
        │  └─────────────────────┘     │                               │
        │                              │                               │
        │                              │  ┌─────────────────────────┐  │
        │                              │  │ Carga formulario con:   │  │
        │                              │  │ • Taxi asignado (auto)  │  │
        │                              │  │ • Fecha actual (auto)   │  │
        │                              │  │ • Hora actual (auto)    │  │
        │  ◄───────────────────────────┤  └─────────────────────────┘  │
        │                              │                               │
        │  ┌─────────────────────┐     │                               │
        │  │ Completa campos:    │     │                               │
        │  │ • Monto: $18.500    │     │                               │
        │  │ • Origen: Aeropuerto│     │                               │
        │  │ • Destino: Hotel    │     │                               │
        ├──│ • Presiona GUARDAR  │────►│                               │
        │  └─────────────────────┘     │                               │
        │                              │                               │
        │                              │  ┌─────────────────────────┐  │
        │                              │  │ VALIDACIONES:           │  │
        │                              │  │ ✓ Monto > 0             │  │
        │                              │  │ ✓ Monto es número       │  │
        │                              │  │ ✓ Taxi existe           │  │
        │                              │  │ ✓ Conductor activo      │  │
        │                              │  └────────────┬────────────┘  │
        │                              │               │               │
        │                              │               ▼               │
        │                              │      ┌───────────────┐        │
        │                              │      │ ¿Validación   │        │
        │                              │      │    OK?        │        │
        │                              │      └───────┬───────┘        │
        │                              │              │                │
        │                              │     ┌────────┴────────┐       │
        │                              │     │ NO              │ SÍ    │
        │                              │     ▼                 ▼       │
        │                              │ ┌────────┐      ┌──────────┐  │
        │                              │ │Retornar│      │ INSERT   │  │
        │                              │ │errores │      │ INTO     │  │
        │  ◄───────────────────────────┤ └────────┘      │ ingresos │  │
        │  "Error: monto inválido"     │                 └────┬─────┘  │
        │                              │                      │        │
        │                              │                      ├───────►│
        │                              │                      │        │
        │                              │                      │   ┌────┴────┐
        │                              │                      │   │ Guardar │
        │                              │                      │   │ registro│
        │                              │                      │   └────┬────┘
        │                              │                      │        │
        │                              │               ◄──────┤────────┘
        │                              │           ID nuevo   │
        │                              │                      │
        │  ◄───────────────────────────┤  ┌─────────────────────────┐
        │  "✓ Carrera registrada"      │  │ Emitir evento WebSocket │
        │  "ID: 1234"                  │  │ → Dashboard Admin       │
        │                              │  └─────────────────────────┘
        │                              │               │
        │                              │               ▼
        │                              │  ┌─────────────────────────┐
        │                              │  │ ADMIN VE EN TIEMPO REAL:│
        │                              │  │ "Nueva carrera $18.500" │
        │                              │  │ "Taxi: ABC-123"         │
        │                              │  │ "Total día: $245.000"   │
        │                              │  └─────────────────────────┘
```

### 6.5 Flujo: Consulta de Información (Admin)

```
╔═══════════════════════════════════════════════════════════════════════════════╗
║                   FLUJO: CONSULTA DE INFORMACIÓN (ADMIN)                       ║
╚═══════════════════════════════════════════════════════════════════════════════╝

                              ┌─────────────────────┐
                              │  ADMIN EN DASHBOARD │
                              └──────────┬──────────┘
                                         │
                                         ▼
                              ┌─────────────────────┐
                              │ Selecciona "Ver     │
                              │ Ingresos"           │
                              └──────────┬──────────┘
                                         │
                                         ▼
                    ┌─────────────────────────────────────┐
                    │           FILTROS DISPONIBLES       │
                    │  ┌─────────────────────────────────┐│
                    │  │ Fecha:    [Desde] - [Hasta]    ││
                    │  │ Taxi:     [Todos ▼]            ││
                    │  │ Conductor:[Todos ▼]            ││
                    │  │ Categoría:[Todas ▼]            ││
                    │  └─────────────────────────────────┘│
                    │              [🔍 BUSCAR]            │
                    └──────────────────┬──────────────────┘
                                       │
                                       ▼
                    ┌─────────────────────────────────────┐
                    │         RESULTADOS EN TABLA         │
                    │  ┌─────────────────────────────────┐│
                    │  │ Fecha  │ Taxi │Conduct│ Monto  ││
                    │  │────────┼──────┼───────┼────────││
                    │  │ 02/01  │ABC123│ Juan  │$18.500 ││
                    │  │ 02/01  │ABC123│ Juan  │$12.000 ││
                    │  │ 02/01  │XYZ789│ Pedro │$25.000 ││
                    │  └─────────────────────────────────┘│
                    │  TOTAL FILTRADO: $55.500            │
                    └──────────────────┬──────────────────┘
                                       │
                         ┌─────────────┴─────────────┐
                         ▼                           ▼
                  ┌─────────────┐             ┌─────────────┐
                  │  Exportar   │             │ Ver detalle │
                  │  a Excel    │             │ de registro │
                  └─────────────┘             └─────────────┘
```

### 6.6 Arquitectura General del Sistema

```
╔═══════════════════════════════════════════════════════════════════════════════╗
║                    ARQUITECTURA GENERAL DEL SISTEMA                            ║
╚═══════════════════════════════════════════════════════════════════════════════╝

┌─────────────────────────────────────────────────────────────────────────────────┐
│                                                                                 │
│    ┌─────────────┐                                      ┌─────────────┐        │
│    │ CONDUCTOR   │                                      │ADMINISTRADOR│        │
│    │   (App)     │                                      │   (Web)     │        │
│    └──────┬──────┘                                      └──────┬──────┘        │
│           │                                                    │               │
│           │  Registra:                          Consulta:      │               │
│           │  • Carreras                         • Dashboard    │               │
│           │  • Gastos                           • Reportes     │               │
│           │                                     • Gestión      │               │
│           │                                                    │               │
│           └──────────────────┬─────────────────────────────────┘               │
│                              │                                                  │
│                              ▼                                                  │
│           ┌─────────────────────────────────────┐                              │
│           │            API / SERVIDOR           │                              │
│           │  ┌─────────────────────────────────┐│                              │
│           │  │ • Autenticación                 ││                              │
│           │  │ • Validación de datos           ││                              │
│           │  │ • Lógica de negocio             ││                              │
│           │  │ • WebSockets (tiempo real)      ││                              │
│           │  └─────────────────────────────────┘│                              │
│           └──────────────────┬──────────────────┘                              │
│                              │                                                  │
│                              ▼                                                  │
│           ┌─────────────────────────────────────┐                              │
│           │          BASE DE DATOS              │                              │
│           │  ┌───────┐ ┌───────┐ ┌───────┐     │                              │
│           │  │Usuarios│ │ Taxis │ │Categorías   │                              │
│           │  └───────┘ └───────┘ └───────┘     │                              │
│           │  ┌───────┐ ┌───────┐ ┌───────┐     │                              │
│           │  │Ingresos│ │Gastos │ │Costos │     │                              │
│           │  └───────┘ └───────┘ └───────┘     │                              │
│           └─────────────────────────────────────┘                              │
│                                                                                 │
└─────────────────────────────────────────────────────────────────────────────────┘
```

---

## 7. PRÓXIMOS PASOS

### Pendientes por definir:
- [ ] Tecnologías a utilizar (Frontend, Backend, Base de datos)
- [ ] Diseño de interfaces (mockups/wireframes)
- [ ] Definición de reportes específicos
- [ ] Flujo de notificaciones/alertas
- [ ] Política de backups
- [ ] Despliegue (hosting, dominio)

### Resumen de Módulos

| Módulo | Usuarios | Funcionalidades Clave |
|--------|----------|----------------------|
| **Autenticación** | Todos | Login, roles, sesiones |
| **Dashboard** | Admin | KPIs en tiempo real, gráficos |
| **Gestión Taxis** | Admin | CRUD taxis, asignación |
| **Gestión Conductores** | Admin | CRUD conductores, estados |
| **Registro Carreras** | Conductor | Formulario rápido, validación |
| **Registro Gastos** | Conductor/Admin | Categorías, comprobantes |
| **Costos Fijos** | Admin | Seguros, impuestos, alertas |
| **Reportes** | Admin | Filtros, exportación Excel/PDF |

---

## LEYENDA DE SÍMBOLOS

```
┌─────────┐
│         │  = Proceso / Acción
└─────────┘

◇─────────◇  = Decisión (Sí/No)

    │
    ▼        = Flujo / Dirección

┌ ─ ─ ─ ─ ┐
│         │  = Datos / Información
└ ─ ─ ─ ─ ┘

╔═════════╗
║         ║  = Título / Sección
╚═════════╝
```

---

**Última actualización:** 2 de enero de 2026

---

## REGISTRO DE SESIONES

### Sesión 1 - 2 de enero de 2026

**Temas tratados:**
1. Explicación de qué es una historia de usuario
2. Definición de historias de usuario para el proyecto (HU-01 a HU-04)
3. Estructura de categorías (Ingresos, Gastos, Costos)
4. Flujograma del proceso de carga de información
5. Diseño completo de la base de datos (6 tablas)
6. Diagramas de flujo del sistema completo
7. Creación de documento HTML con diagramas visuales

**Archivos creados:**
- `BITACORA.md` - Este documento
- `DIAGRAMAS_DE_FLUJO.html` - Diagramas visuales para la propuesta

**Pendiente para próxima sesión:**
- [ ] Definir tecnologías (Frontend, Backend, BD)
- [ ] Crear mockups/wireframes de las interfaces
- [ ] Definir reportes específicos
- [ ] Configurar flujo de notificaciones
- [ ] Planificar despliegue

**Estado:** Fase de planificación completada. Listo para continuar con diseño de interfaces o desarrollo.

---
