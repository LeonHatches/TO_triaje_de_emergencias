# Informe de la Parte 2 · Sistema de Triaje de Emergencias

La Parte 2 amplía el proyecto Swing existente con reevaluación, monitoreo, puestos de atención, simulación y expediente clínico digital. La interfaz sigue usando FlatLaf, Inter, iconos Lucide y los componentes de la Parte 1.1. El trabajo se realizó en el repositorio local y se verificó con bases y pacientes de prueba. Las reevaluaciones alimentan el expediente y las asignaciones alimentan el monitoreo. El simulador comparte el catálogo y la regla de prioridad.

## Ejecución y datos de demostración

Usa **JDK 22 o posterior** y Maven 3.9 o posterior. Ejecuta estos comandos desde la raíz del proyecto.

```powershell
mvn verify
java "-Dtriaje.db=triaje-parte-2-demo.sqlite" -jar .\target\sistema-triaje-1.0.0-app.jar
```

El JAR con dependencias se genera en `target`. En Windows, también puedes abrir `Ejecutar-Triaje.cmd` después de compilar. Sin la propiedad `triaje.db`, la aplicación usa `~/.sistema-triaje/triaje.sqlite` y migra su esquema al iniciar. Para la exposición, registra pacientes ficticios en una base dedicada.

## 1. Triaje dinámico y monitoreo

### Funcionamiento y archivos

| Archivos | Métodos y responsabilidades |
|---|---|
| Nuevos `objetos/Reevaluacion.java`, `interfaz/Monitoreo.java`, `controlador/MonitoreoController.java` | El record representa el nivel y la prioridad antes y después, la fecha y el motivo. La pantalla muestra totales y barras por nivel. El controlador consulta periódicamente en segundo plano mientras la pantalla está visible. |
| Modificados `ServicioTriaje.java`, `TriajeRepository.java`, `TriajeSQLite.java`, `PacienteTriaje.java`, `FilasSQLite.java` y `BaseSQLite.java` | `reevaluar` exige motivo y cambio de clasificación. SQLite registra el cambio y actualiza el episodio en la misma transacción. `PacienteTriaje.evaluado()` se obtiene de la reevaluación más reciente o de la llegada original. |
| Modificados `TriajeController.java`, `ListaPacientes.java`, `EventosTriaje.java`, `VentanaPrincipal.java` y `Aplicacion.java` | El controlador conecta el formulario de reevaluación, los avisos y el temporizador. Observer notifica el cambio y la cola se vuelve a ordenar con el Strategy existente. |
| Nueva `ReevaluacionSQLiteTest.java` | Comprueba cambio de posición, llegada original, motivo inicial, persistencia del historial y reversión transaccional. |

Antes, el ingreso fijaba la clasificación para toda la espera. Ahora, la Vista permite editar el nivel y la prioridad de una visita en espera. El motivo clínico inicial y la fecha de llegada se conservan. El historial registra ambas clasificaciones y el motivo. Los intervalos del monitoreo generan un aviso visual y la decisión de reevaluar pertenece al usuario.

La columna **Espera** cuenta minutos completos desde la llegada. El aviso se activa cuando transcurre el intervalo configurado desde la evaluación más reciente. Cada nivel admite de 0 a 1440 minutos. El valor inicial 0 desactiva el aviso. Los intervalos son parámetros académicos.

El monitoreo muestra visitas en espera, en atención y atendidas hoy. **Espera media actual** es el promedio de los minutos transcurridos para quienes siguen en la cola. Las barras distribuyen esa cola por nivel. Los atendidos del día se cuentan por fecha de finalización según el reloj local. La disponibilidad de puestos se incorpora en el segundo bloque.

### Clases y secuencia

```plantuml
@startuml parte-2-1-clases
class ListaPacientes
class TriajeController
class Monitoreo
class MonitoreoController
class ServicioTriaje
class EventosTriaje
class ColaAtencionTreap
interface TriajeRepository
class TriajeSQLite
class Reevaluacion <<record>>

TriajeController --> ListaPacientes
MonitoreoController --> Monitoreo
TriajeController --> ServicioTriaje
MonitoreoController --> ServicioTriaje
ServicioTriaje --> EventosTriaje
ServicioTriaje --> ColaAtencionTreap
ServicioTriaje --> TriajeRepository
TriajeSQLite ..|> TriajeRepository
TriajeSQLite ..> Reevaluacion
@enduml
```

```plantuml
@startuml parte-2-1-reevaluar
actor Usuario
participant ListaPacientes as Vista
participant TriajeController as Controlador
participant ServicioTriaje as Servicio
participant TriajeSQLite as Repositorio
participant EventosTriaje as Eventos

Usuario -> Vista : seleccionar visita y completar motivo
Vista -> Controlador : alReevaluar(episodio)
Controlador -> Servicio : reevaluar(id, nivel, prioridad, motivo)
Servicio -> Repositorio : guardar reevaluación y clasificación
alt la visita sigue en espera y el cambio es válido
    Repositorio --> Servicio : confirmación y DNI
    Servicio -> Eventos : EPISODIO_REEVALUADO
    Eventos -> Controlador : solicitar actualización
    Controlador -> Servicio : pendientes()
    Servicio --> Controlador : cola ordenada
    Controlador -> Vista : mostrarEpisodios
else operación inválida o fallo de escritura
    Repositorio --> Controlador : error, sin cambio confirmado
end
@enduml
```

### Demostración

Registra dos pacientes ficticios con niveles diferentes. En **Cola de espera**, selecciona el segundo, pulsa **Reevaluar**, asigna un nivel que lo coloque primero y escribe un motivo. Comprueba el reordenamiento y el aviso de cambio de primera posición. En **Monitoreo**, abre **Intervalos de reevaluación** y configura un intervalo para el ejercicio.

## 2. Atención simultánea y puestos médicos

### Funcionamiento y archivos

| Archivos | Métodos y responsabilidades |
|---|---|
| Nuevos `objetos/PuestoAtencion.java`, `objetos/SituacionPaciente.java`, `interfaz/PuestosAtencion.java` y `persistencia/MigracionPuestos.java` | Los objetos representan la asignación y el estado operativo. Atenciones muestra puestos libres u ocupados y permite configurar su cantidad. La migración conserva los ID de episodio y reconstruye las restricciones. |
| Modificados `ServicioAtencion.java`, `AtencionRepository.java`, `AtencionesSQLite.java` y `BaseSQLite.java` | `asignar` revalida el primer episodio y el puesto en la escritura. `reanudar` consulta la asignación persistida. `finalizar` comprueba puesto, ID, DNI e inicio, guarda el registro y libera el puesto de manera atómica. |
| Modificados `PacienteTriaje.java`, `ServicioTriaje.java`, `TriajeRepository.java`, `TriajeSQLite.java` y `EventosTriaje.java` | Permiten el estado `EN_ATENCION`, protegen contra visitas activas duplicadas y publican cambios de asignación y puestos. |
| Modificados `AtencionController.java`, `AtencionPaciente.java`, `PacienteController.java`, `PanelIngresarPaciente.java`, `BuscarPacientes.java`, `Monitoreo.java`, `VentanaPrincipal.java` y `Aplicacion.java` | Integran la Vista de puestos con Cola, Admisión y Pacientes. Se puede cambiar de atención y conservar el texto pendiente de guardar durante la sesión. |
| Nueva `PuestosSQLiteTest.java`. Se adaptaron `FlujoSQLiteTest.java` y `ControladoresSwingTest.java` | Cubren el ciclo nuevo, la asignación concurrente, la recuperación de estados, el rechazo de duplicados y la reversión de un guardado fallido. |

Antes, abrir un formulario dejaba la visita en espera hasta guardar. El flujo actual es `EN_ESPERA → EN_ATENCION → ATENDIDO`. Asignar retira la visita de la cola. Guardar cierra esa asignación, independientemente de los ingresos o cambios de posición posteriores.

Los puestos se identifican por número. Hay dos por defecto y se pueden configurar de uno a veinte. La reducción solo procede si los puestos que se retiran están libres. Al reiniciar se recuperan puesto, episodio e inicio de las atenciones activas. El texto aún pendiente de guardar se conserva durante la sesión en cada formulario y se pierde al cerrar la aplicación.

La escritura que asigna verifica en SQLite el orden nivel → prioridad → llegada → ID. Esta comprobación reproduce el comparador, dentro de la misma operación que cambia el estado, para rechazar una primera posición desactualizada aun con dos conexiones abiertas. Las restricciones de unicidad protegen el episodio activo de cada DNI y el uso de cada puesto.

### Clases y secuencia

```plantuml
@startuml parte-2-2-clases
class PuestosAtencion
class AtencionController
class ServicioAtencion
interface AtencionRepository
class AtencionesSQLite
class BaseSQLite
class PuestoAtencion <<record>>
class PacienteTriaje <<record>>
class Registro <<record>>

AtencionController --> PuestosAtencion
AtencionController --> ServicioAtencion
ServicioAtencion --> AtencionRepository
AtencionesSQLite ..|> AtencionRepository
AtencionesSQLite --> BaseSQLite
ServicioAtencion ..> PuestoAtencion
PuestoAtencion --> "0..1" PacienteTriaje : episodio asignado
Registro --> PacienteTriaje
@enduml
```

```plantuml
@startuml parte-2-2-atender
actor Usuario
participant AtencionController as Controlador
participant ServicioAtencion as Servicio
participant AtencionesSQLite as Repositorio
database SQLite as BD

Usuario -> Controlador : asignar primera visita al puesto
Controlador -> Servicio : asignar(puesto, idEsperado)
Servicio -> Repositorio : asignar(puesto, idEsperado, inicio)
Repositorio -> BD : validar primera posición y ocupar puesto
BD --> Repositorio : episodio EN_ATENCION
Repositorio --> Controlador : datos de la asignación persistida

Usuario -> Controlador : guardar afección y receta
Controlador -> Servicio : finalizar(asignacion, afeccion, receta)
Servicio -> Repositorio : finalizar(puesto, registro)
Repositorio -> BD : validar asignación, cerrar, guardar y liberar
BD --> Repositorio : confirmación de la transacción
Repositorio --> Controlador : mostrar puesto disponible
@enduml
```

### Demostración

Con dos visitas en cola, abre **Atenciones**, selecciona un puesto libre y pulsa **Asignar al primero**. Vuelve a Atenciones y repite con otro puesto. En **Monitoreo**, comprueba que ambos están ocupados. Cierra y vuelve a abrir el JAR con la misma base de demostración y usa **Continuar atención**. Al guardar la afección y la receta se libera exclusivamente ese puesto. Mientras la otra visita siga activa, Admisión bloqueará un nuevo episodio para su DNI.

## 3. Simulador de emergencias masivas

### Funcionamiento y archivos

| Archivos | Métodos y responsabilidades |
|---|---|
| Nuevos `servicio/ServicioSimulacion.java`, `interfaz/Simulador.java` y `controlador/SimuladorController.java` | `comparar` crea una carga ficticia con semilla y la ejecuta con los dos números de puestos. `simular` avanza entre llegadas y finalizaciones. El controlador utiliza `EjecutorSwing` y la Vista presenta tabla y gráfico. |
| Modificados `VentanaPrincipal.java` y `Aplicacion.java` | Agregan la ruta **Simulador** y entregan el catálogo precargado de motivos. |
| Nueva `SimuladorTest.java` | Verifica los resultados numéricos de un escenario controlado, la reproducibilidad, el intercambio de A y B y el aislamiento respecto a SQLite. |

En demanda habitual llega un paciente por intervalo. En llegada masiva se usan grupos de hasta cinco pacientes por intervalo. La semilla fija el sorteo de motivos y duraciones. La misma lista de llegadas se ejecuta con los puestos A y B. El comparador de producción y el Treap ordenan la cola en memoria. Una cola de prioridad independiente ordena los minutos de finalización. El motor avanza en tiempo virtual y recibe el catálogo como lista, sin depender de repositorios.

- **Generados** incluye las llegadas del horizonte configurado. El formulario exige un horizonte suficiente para incluir la última llegada.
- **Atendidos** han terminado al cierre. **En atención** ya comenzaron y siguen ocupando un puesto. **En espera** aún no han comenzado.
- **Espera media, máxima y por nivel** se calculan desde la llegada hasta el inicio para quienes iniciaron atención dentro del horizonte. Un nivel sin inicios se muestra con un guion.
- El gráfico toma el tamaño de la cola después de procesar las llegadas, liberaciones y nuevos inicios de cada instante virtual.

### Clases y secuencia

```plantuml
@startuml parte-2-3-clases
class Simulador
class SimuladorController
class ServicioSimulacion
class "ServicioSimulacion.Configuracion" as Configuracion <<record>>
class "ServicioSimulacion.Resultado" as Resultado <<record>>
class "ServicioSimulacion.Comparacion" as Comparacion <<record>>
class Treap
class PrioridadTriaje

SimuladorController --> Simulador
SimuladorController --> ServicioSimulacion
ServicioSimulacion ..> Configuracion
ServicioSimulacion ..> Comparacion
Comparacion *-- "2" Resultado
ServicioSimulacion ..> Treap
ServicioSimulacion ..> PrioridadTriaje
@enduml
```

```plantuml
@startuml parte-2-3-simular
actor Usuario
participant Simulador as Vista
participant SimuladorController as Controlador
participant EjecutorSwing as Ejecutor
participant ServicioSimulacion as Motor

Usuario -> Vista : configurar escenarios A y B
Vista -> Controlador : alSimular()
Controlador -> Ejecutor : ejecutar en segundo plano
Ejecutor -> Motor : comparar(configuracion)
Motor -> Motor : generar una lista con semilla
Motor -> Motor : simular(llegadas, horizonte, puestos A)
Motor -> Motor : simular(llegadas, horizonte, puestos B)
Motor --> Ejecutor : Comparacion(A, B)
Ejecutor --> Vista : mostrar resultados en el EDT
@enduml
```

### Demostración

En **Simulador**, usa llegada masiva, 60 ficticios, dos minutos entre grupos, duraciones de 4 a 12 minutos, un horizonte de 120 minutos y la semilla 2026. Compara dos y cuatro puestos. Repite la configuración para obtener los mismos resultados. Consulta después **Cola de espera** o **Atenciones** para comprobar que conservan sus datos.

## 4. Expediente clínico y documentos PDF

### Funcionamiento y archivos

| Archivos | Métodos y responsabilidades |
|---|---|
| Nuevos `objetos/DatosClinicos.java` y `documentos/DocumentosClinicosPdf.java` | El record encapsula antecedentes, alergias y medicación. `expediente` reúne esos datos y la historia. `constancia` genera un documento para una visita atendida. |
| Modificados `PacienteRepository.java`, `PacientesSQLite.java`, `ServicioPacientes.java`, `BaseSQLite.java` y `MigracionPuestos.java` | `guardarDatosClinicos` hace una escritura por DNI. `buscarFicha` agrega los datos, las atenciones y las reevaluaciones existentes. La versión 3 agrega una tabla. |
| Modificados `BuscarPacientes.java`, `PacienteController.java`, `Aplicacion.java` y `pom.xml` | Integran consulta, edición, filtro por visita y guardado PDF en segundo plano. Maven incorpora PDFBox 3.0.8 y mantiene los avisos de las dependencias en el JAR. |
| Nueva `ExpedienteTest.java`. Se adaptaron las composiciones de las pruebas de integración y Swing | Comprueba persistencia de la edición, migración desde una base con puestos asignados y contenido extraído de los dos PDF, incluyendo paginación y acentos. |

Antes, Pacientes mostraba identidad, registros de atención y receta. La ficha actual agrega datos clínicos editables y permite consultar las reevaluaciones de todas las visitas o filtrar por ID. El historial usa los registros existentes. En el detalle se muestran llegada, inicio, fin, clasificación, motivo, afección y receta.

**Expediente PDF** exporta identidad, datos clínicos, historial y reevaluaciones. **Constancia PDF** usa la visita seleccionada e incluye su ID, las fechas, el motivo de ingreso, la clasificación al atender, la afección y la receta. Si la clasificación cambió, se incluye también la inicial. Los dos encabezados identifican la salida como **Sistema académico de demostración**. Se usa la tipografía Inter embebida y el archivo se escribe primero en un temporal de la carpeta de destino. [Apache PDFBox](https://pdfbox.apache.org/3.0/getting-started.html)

### Clases y secuencia

```plantuml
@startuml parte-2-4-clases
class BuscarPacientes
class PacienteController
class ServicioPacientes
class "ServicioPacientes.Ficha" as Ficha <<record>>
interface PacienteRepository
interface AtencionRepository
interface TriajeRepository
class PacientesSQLite
class DatosClinicos <<record>>
class DocumentosClinicosPdf

PacienteController --> BuscarPacientes
PacienteController --> ServicioPacientes
PacienteController ..> DocumentosClinicosPdf
ServicioPacientes --> PacienteRepository
ServicioPacientes --> AtencionRepository
ServicioPacientes --> TriajeRepository
PacienteRepository <|.. PacientesSQLite
ServicioPacientes ..> Ficha
Ficha *-- DatosClinicos
DocumentosClinicosPdf ..> Ficha
@enduml
```

```plantuml
@startuml parte-2-4-expediente
actor Usuario
participant BuscarPacientes as Vista
participant PacienteController as Controlador
participant ServicioPacientes as Servicio
participant PacientesSQLite as Datos
participant DocumentosClinicosPdf as PDF

Usuario -> Vista : buscar por DNI
Vista -> Controlador : alBuscar(dni)
Controlador -> Servicio : buscarFicha(dni)
Servicio -> Datos : buscar y consultar datos clínicos
Servicio -> Servicio : agregar atenciones y reevaluaciones
Servicio --> Vista : presentar expediente

Usuario -> Vista : elegir Expediente PDF y destino
Vista -> Controlador : alExportar(ficha)
Controlador -> Servicio : consultarFicha(dni)
Servicio --> Controlador : expediente actualizado
Controlador -> PDF : expediente(destino, ficha)
PDF --> Controlador : confirmar escritura local
Controlador -> Vista : mostrar resultado
@enduml
```

### Demostración

Busca por DNI el paciente ficticio atendido en el segundo bloque. En **Datos clínicos**, escribe antecedentes de muestra, una alergia de prueba y una medicación ficticia. Guarda y vuelve a buscar el mismo DNI. Abre **Reevaluaciones** y selecciona la visita. Exporta el **Expediente PDF** y selecciona una fila del historial para exportar la **Constancia PDF**.

## Esquema SQLite y compatibilidad

| Ampliación | Restricciones y datos que conserva |
|---|---|
| `reevaluaciones` e `intervalos_reevaluacion` | El historial referencia al episodio y a los niveles. Conserva prioridad y nivel anteriores y nuevos, motivo y fecha. Hay un índice por episodio, fecha e ID. Los intervalos se almacenan por nivel. |
| Versión 2, `episodios` y `puestos` | Se reconstruye `episodios` en una transacción y se copian los ID, estados y datos originales. `puesto` e `inicio_atencion` son obligatorios en atención. Los índices parciales garantizan un episodio activo por DNI y un episodio por puesto ocupado. Las referencias de atenciones y reevaluaciones se comprueban con `foreign_key_check`. |
| Versión 3, `datos_clinicos` | Relación de cero o una fila por paciente mediante el DNI como clave primaria y foránea. Una base con puestos y atenciones activas mantiene sus asignaciones al agregar esta tabla. |

La inicialización aplica las versiones pendientes de manera transaccional. Las operaciones de escritura ordinarias usan claves foráneas activas. Los formularios y las pruebas acceden a SQLite mediante los repositorios. [Procedimiento de migración de SQLite](https://sqlite.org/lang_altertable.html)

## Conceptos y patrones reutilizados

- **MVC y responsabilidad única.** Swing gestiona presentación y entrada, los controladores coordinan el flujo y los servicios encapsulan reglas y contratos de datos.
- **Observer.** `EventosTriaje` notifica reevaluaciones, asignaciones y cierres después de confirmarlos. Los consumidores invocan `EjecutorSwing.enEdt` para reaccionar en Swing.
- **Strategy y Adapter.** El comparador `PrioridadTriaje.POR_URGENCIA` es una estrategia reutilizada por la cola y el simulador. `ColaAtencionTreap` conserva su papel como adaptador del Treap para las consultas de la cola real.
- **Repository y dependencia de abstracciones.** Los servicios conocen interfaces y la aplicación compone implementaciones SQLite. La búsqueda conserva el B-Tree, la cola el Treap y el historial el recorrido de LinkedList mediante Iterator.
- **Command funcional y Template Method.** Las lambdas se pasan al ejecutor como `Callable<? extends T>`. `SwingWorker` define el ciclo con `doInBackground` y `done`. Los receptores `Consumer<? super T>` reciben resultados de forma tipada en el EDT.
- **Encapsulamiento y relaciones.** Los records expresan datos de reevaluación y asignación. Una atención referencia a su episodio y la ficha compone sus datos clínicos e historiales. El comparador tipado y las interfaces funcionales reutilizan genéricos y referencias a métodos. Las operaciones de persistencia propagan fallos y revierten la transacción.

## Pruebas e integración

| Etapa | Commit local | Resultado de `mvn verify` |
|---|---|---|
| Antes de la Parte 2 | `c0e386f` registra la base de la Parte 1.1 después de verificarla | 14 aprobadas |
| Parte 2.1 | `747de06` | 16 aprobadas |
| Parte 2.2 | `bd5ea06` | 19 aprobadas |
| Parte 2.3 | `d0c7700` | 22 aprobadas |
| Parte 2.4 | `e4b4086` | 25 aprobadas |
| Parte 2.5 | Integración y documentación | 25 aprobadas, 0 fallos, 0 errores y 0 omitidas |

La verificación final usó Maven 3.9.11 y JDK 23.0.2 con compilación `--release 22`. Se ejecutó en Windows un recorrido automatizado sobre la interfaz iniciada desde las clases del JAR. Se comprobó el flujo con Java 23 y se repitió sobre el JAR final con Eclipse Temurin 22.0.2. Se comprobó monitoreo, reevaluación con reordenamiento, dos atenciones abiertas, recuperación del borrador al cambiar de puesto, finalización, simulación, consulta y edición del expediente, filtro de reevaluaciones y ambas exportaciones. Se revisaron capturas de Swing a tamaño nominal y mínimo y se renderizaron los dos PDF ficticios para comprobar la legibilidad. Las pruebas automatizadas también cubren la recuperación tras reiniciar y los documentos de varias páginas.

## Límites del alcance académico

- El simulador compara cantidades de puestos bajo la prioridad por triaje. La comparación experimental con FIFO queda como opción futura.
- El texto provisional de la atención dura lo que dura la sesión. Al volver a abrir la aplicación se conserva la asignación y el inicio.
- El esquema actualizado se migra hacia adelante. Para demostrar la Parte 1, usa una copia de su base tomada antes de la migración.
- La edición clínica usa campos de texto. Los PDF se guardan localmente e identifican la aplicación como una demostración académica. Los caracteres sin glifo en Inter se muestran como signos de interrogación.
