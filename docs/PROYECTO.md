# Propuesta de proyecto: Timely

<img src="icono_app.png" alt="alt text" width="200">

## Datos del Equipo

* **Nombre del Proyecto:** Timely
* **Equipo:** AIAEA
* **Miembros del Equipo:**
  * Aaron Quirant Chacón (Gestor)
  * Álvaro Monsonis Mas (Analista)
  * Ayrton Didier Sella (Divergente)
  * Erick Palma Banda (Analista)
  * Illia Zhuravel (Colaborador)
* **Curso:** 2 DAM A
* **Fecha de inicio:** 22|29/11/2026

## Alineación con los Objetivos de Desarrollo Sostenible (ODS)

* **ODS 04: Educación de calidad:** Garantizar una educación inclusiva y de calidad. Nuestra aplicación facilita el seguimiento de las faltas de asistencia y la organización de las actividades académicas, ayudando al alumnado a mantener un mejor control de sus responsabilidades.
* **ODS 12: Producción y consumo responsables:** Reducir la generación de residuos mediante la prevención, reducción, reciclaje y reutilización. Nuestra aplicación sustituye documentos físicos por registros digitales, reduciendo el consumo de papel.
* **ODS 15: Vida de ecosistemas terrestres:** Promover la gestión sostenible de los bosques y luchar contra la deforestación. Al reducir el uso de papel mediante la digitalización, contribuimos indirectamente a disminuir la presión sobre los recursos forestales.

## Descripción del Problema

En el día a día, organizar y gestionar correctamente las tareas y actividades puede convertirse en un desafío. La acumulación de responsabilidades, la falta de planificación y la dificultad para llevar un seguimiento de las obligaciones hacen que, en muchas ocasiones, se olviden fechas importantes, entregas de trabajos, exámenes, reuniones o compromisos personales.

Además, no siempre resulta sencillo tener toda la información organizada en un mismo lugar, lo que puede provocar confusiones con los horarios de clase o de trabajo, una mala distribución del tiempo y dificultades para establecer prioridades.

## Descripción de la Solución Propuesta

Nuestra aplicación ofrece una solución práctica e intuitiva para mejorar la organización y la gestión del tiempo en el día a día, permitiendo a los usuarios tener toda su planificación académica y laboral centralizada en un único lugar, directamente desde su dispositivo móvil u ordenador.

A través de la aplicación, es posible crear y consultar horarios escolares o laborales, organizar las actividades diarias y añadir eventos importantes, como exámenes, entregas de trabajos, reuniones o cualquier otro compromiso. Además, cuenta con un sistema de notificaciones y recordatorios que avisa al usuario de los próximos eventos y fechas relevantes, ayudándole a evitar olvidos y a cumplir con sus responsabilidades.

Por otro lado, incorpora una funcionalidad específica para registrar y gestionar las faltas de asistencia, permitiendo llevar un seguimiento de las ausencias y consultar la información de forma rápida y sencilla.

## Actores y Roles

* **Usuario:** Es el estudiante o profesor que utiliza la aplicación para consultar su horario académico, visualizar las actividades y eventos programados, recibir notificaciones y consultar sus faltas de asistencia, permitiéndole organizar mejor sus responsabilidades académicas.
   - **Propietario (Administrador):** Usuario que crea un horario y tiene permisos completos para gestionarlo, pudiendo crear, modificar y eliminar actividades, eventos y franjas horarias. También puede invitar a otros usuarios para que accedan a su horario.
   - **Invitado (Lector):** Usuario que accede a un horario mediante una invitación del propietario. Puede consultar las actividades, horarios y eventos, pero no tiene permisos para crear, modificar ni eliminar información.

## Arquitectura general

La solución estará compuesta por dos aplicaciones independientes que compartirán el modelo de datos y, en una fase posterior, los servicios de sincronización.

```mermaid
flowchart LR
    subgraph FC["Timely"]
        D["App Android"]
        A["App WPF"]

        subgraph S["Servidor"]
            API["API REST<br/>Java"]
            DB[("MySQL<br/>BD")]
            API -->|ORM| DB
        end

        D -->|HTTP| API
        A -->|HTTP| API
    end
```

   * **Aplicación Android:** Implementa una arquitectura MVI (Model-View-Intent) con flujo unidireccional de datos (UDF / Unidirectional Data Flow), estado inmutable (UiState), eventos de usuario (UiIntent) y efectos secundarios (UiEffect).
   * **Aplicación WPF:** Aplicación de escritorio desarrollada con C# y WPF (.NET), destinada a la administración y gestión centralizada del sistema. Implementará una arquitectura MVVM (Model-View-ViewModel), separando la interfaz gráfica de la lógica de negocio y el acceso a datos.

## Casos de Uso Principales (Modelo Unificado)

| Caso de Uso | Descripción | Prioridad |
| --- | --- | --- |
| 1 | **Inicio sesión usuario:** Los diferentes tipos de usuarios pueden acceder a su cuenta. | Alta |
| 2 | **Crear y gestionar actividades:** Crear materias, turnos de trabajo o tareas con nombre, color, ubicación, contacto y horas planificadas | Alta |
| 3 | **Asignar actividades al horario:** Ubicar actividades en franjas horarias semanales recurrentes (día de la semana, hora inicio/fin) | Alta |
| 4 | **Visualizar cuadrícula de horario:** Vista interactiva diaria y semanal con Jetpack Compose | Alta |
| 5 | **Modificar y eliminar franjas horarias:** Editar horas o eliminar franjas recurrentes del horario | Alta |
| 6 | **Cancelar instancia puntual de horario:** Anular una clase o turno en una fecha específica sin afectar la regla recurrente semanal | Alta |
| 7 | **Cálculo y seguimiento del total de horas:** Visualizar automáticamente el cómputo total de horas semanales y por actividad | Alta |
| 8 | **Introducir y modificar eventos en la agenda:** Registrar exámenes, entregas o reuniones asociados a una actividad o fecha específica | Media |
| 9 | **Consultar eventos:** Calendario y feed cronológico de eventos próximos | Media |
| 10 | **Registrar faltas de asistencia:** Anotar faltas justificadas/no justificadas vinculadas a actividades con control de asistencia | Media |
| 11 | **Control y alerta de faltas restantes:** Cálculo automático de horas de falta restantes según el límite establecido | Media |
| 12 | **Notificaciones y recordatorios:** Avisos push locales previos al inicio de actividades o eventos (WorkManager / AlarmManager) | Media |
| 13 | **Detección y resolución de solapamientos:** Advertir o prevenir colisiones entre actividades en la misma franja horaria | Media |
| 14 | **Gestión de permisos:** El usuario tiene restricciones para modificar y el administrador tiene permisos totales | Media |
| 15 | **Conexión remota:** Respaldo y sincronización con base de datos / API en la nube | Media |
| 16 | **Panel de administración WPF:** Mostrar un resumen general de actividades, horarios, eventos y usuarios desde la aplicación de escritorio. | Media |
| 17 | **Gestión de usuarios WPF:** Permitir consultar, invitar y gestionar los usuarios que tienen acceso a los horarios compartidos. | Media |
| 18 | **Modificar datos usuario:** Ajustar tema visual (claro/oscuro), horas visibles del horario y datos de usuario (nombre, correo) | Baja |
| 19 | **Contactar vía correo electrónico:** Apertura directa del gestor de correo (Intent Android) con el contacto asignado a la actividad | Baja |
| 20 | **Exportar e importar horario y datos!:** Exportación de cuadrícula y eventos a JSON / iCalendar (.ics) mediante SAF (Storage Access Framework) y carga de horarios compartidos en formato estándar | Baja |
| 21 | **Gestión de copias de seguridad WPF:** Permitir generar y restaurar copias de seguridad de la información almacenada. | Baja |
| 22 | **Configuración general WPF:** Permitir modificar las preferencias generales y opciones de funcionamiento de la aplicación de escritorio. | Baja |

## Riesgos y mitigación

| Riesgo | Mitigación |
| --- | --- |
| Conflictos y solapamiento de horarios | Algoritmo de validación de solapamiento en el Reducer/ViewModel (MVI) antes de persistir franjas |
| Cancelación puntual alterando recurrencia | Tabla de excepciones (`SlotCancellationEntity`) que anula solo la fecha indicada |
| Falta de experiencia en Android / Compose | Uso de documentación oficial de Jetpack Compose, patrones recomendados e IA como apoyo |
| Falta de compromiso | Reuniones semanales y revisión de progreso según calendario de Sprints |
| Falta de experiencia en Git | Flujo de trabajo con ramas por funcionalidad y revisiones de código |
| Fiabilidad de notificaciones en segundo plano | Uso de `WorkManager` y `AlarmManager` con gestión de canales y permisos de Android 13+ |

## Planificación aproximada Sprints por quincena

### Calendario de Sprints y Fases de Desarrollo

|   Sprint    |   Fechas   | Objetivo Principal | Entregable Clave |
| :--------: | :--------: | :----------------- | :--------------- |
| 1 | 07/12/2026 - 20/12/2026 | Prototipado UI/UX | Prototipos navegables en Figma de la App móvil y de la App de escritorio |
| 2 | 07/01/2027 - 17/01/2027 | Modelo de dominio y mocks en Kotlin, base de datos en Java | Clases de dominio con mocks en Kotlin y definir estructura base de datos(import.sql) |
| 3 | 18/01/2027 - 31/01/2027 | Frontend móvil y WPF | Implementación de pantallas en Android (material3, JetPackCompose, MVI), implementación vistas xaml |
| 4 | 01/02/2027 - 14/02/2027 | Lógica del Frontend | Edición de eventos, actividades, horarios, etc... |
| 5 | 15/02/2027 - 28/02/2027 | Crear servidor API Rest | Servidor API Rest |
| 6 | 01/03/2027 - 14/03/2027 | Conexiones Frontend - Backend | Mostrar y editar datos del backend en el frontend |

### Reparto de Funcionalidades Individuales (Fase FE)

1. **Aaron Quirant Chacón (Gestor)** - Desarrollo de la ventana principal, navegación entre secciones y dashboard administrativo.
2. **Álvaro Monsonis Mas (Analista)** - Desarrollo de las interfaces de gestión de actividades, categorías y horarios.
3. **Ayrton Didier Sella (Divergente)** - Desarrollo del calendario, gestión de eventos y visualización de estadísticas.
4. **Erick Palma Banda (Analista)** - Desarrollo del inicio de sesión, gestión de usuarios, permisos y control de asistencia.
5. **Illia Zhuravel (Colaborador)** - Desarrollo de la configuración, importación y exportación de datos y copias de seguridad.

## Organización repositorio

```txt
https://github.com/aiaea-dam/proyecto.git
|-- docs/
|     |-- PROYECTO.md
|     |-- icono_app.png
|     |-- sprints
|            |-- sprint1
|                   |-- planning.md
|     |-- diarios
|            |-- Aaron_Quirant.md
|            |-- Alvaro_Monsonis.md
|            |-- Ayrton_Sella.md
|            |-- Erick_Palma.md
|            |-- Illia_Zhuravel.md
|-- backend/
|-- frontend-android/
|-- frontend-wpf/
```
