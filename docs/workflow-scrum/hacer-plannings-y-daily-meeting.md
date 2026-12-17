# Cómo hacer plannings y daily meetings

Es trabajo del Scrum Master redactar los plannings y organizar y anotar las 
daily meetings

Lo mejor es escribirlos nosotros, antes que usar un LLM para redactar. Y si lo 
hacemos, que sea corto, que vamos a leerlo nosotros al final.

## 1. Elegir el scrum master

Para comenzar un sprint, hay que elegir el scrum master. Podemos cambiar la 
estrategia para elegirlo. Por ahora, lo hacemos aleatorio, o si todos estamos 
de acuerdo con alguien en concreto.

## 2. Redactar plannings

Antes de poder trabajar, definiremos un sprint planning. Es dónde anotamos y
asignamos las tareas que realizaremos durante el sprint.

### Escructura de un planning

Para hacer un planning, el Scrum Master debe escribir:

1. Apartado de información
    - Nombre
    - Sprint actual
    - La fecha con hora y (duración)
    - Dónde lo hemos hecho (ej: discord o en clase)
    - El scrum master de este sprint
        * también llamado facilitador
    - Quién ha asistido y quién no.
2. Apartado de tareas
    - Listado de tareas, relacionadas. Con su # correspondiente
    - Deben estar asignadas a alguien y tener una prioridad
    - **También debe estar definido en GitHub con asignación y prioridad**
        - Puedes hacerlo desde la [view del Proyecto](https://github.com/orgs/aiaea-dam/projects/2)
        - Si no tienes un CU que tenga relación directa, usa el que antes vayas 
          a hacer. Por ejemplo: [CU 2 (#18)](https://github.com/aiaea-dam/proyecto/issues/18)
    - Por ejemplo:
```markdown
- Crear proyecto base Android vacío. 
    - Asignado: Aaron
    - Prioridad: Alta
    - [Issue #37](https://github.com/aiaea-dam/proyecto/issues/37)
```

3. Apartado de decisiones tomadas
    - Una lista enumerada sirve
    - Por qué decidimos hacer una cosa en vez de otra
    - Qué decidimos cambiar
    - etc...
    - Solo las decisiones importantes

### Dónde debe estar

Un `planning.md` dentro de la carpeta del sprint actual.

En `docs/sprints/sprint 1/planning.md`. Reemplaza el 1 por el sprint actual.

## 3. Organizar y redactar daily meetings

Durante los daily meetings, o dailies, haremos un seguimiento de lo trabajado.
Es una reunión corta, de 5 minutos, máximo 10.
 
> Si necesitamos hacer una reunión, fuera del Sprint planning, se creará un
> issue nuevo y quedarán guardadas las decisiones que tomemos ahí. En la daily
> sólo pondremos que la hemos hecho, y un resumen de la decisión final como 
> mucho.

**Es muy importante hacerlas, porque reemplazan a los diarios, y es con lo
que nos van a evaluar. Dicho de otra forma, es importante.**

### Escructura de un daily

1. Apartado información
    - Los mismos datos que en el planning.
2. Apartado tareas e impedimentos, por persona
    1. Qué hemos hecho
    2. Qué vamos a hacer
    3. Qué impedimentos hemos tenido
    - Por ejemplo:
3. Decisiones (opcional)

```markdown
- Ayrton
    1. Hecho: Creado plantillas en Stitch que se ven como Material 3
    2. Pendiente: Implementar en figma
    3. Impedimentos: Bloqueo de cuenta Google, y estilado M3 desde stitch
```

### Dónde debe estar

Dentro de de una carpeta `daily/` en la carpeta del sprint.

En `docs/sprints/sprint 1/daily/daily1.md`. Reemplaza el 1 por el sprint actual.

## 4. Sprint review

No tenemos un flujo de trabajo establecido. Hay que hablar con Juanjo para ver
cómo hacerlo.