# Guía de estudio del equipo

Guía para preparar la exposición del Sistema de Triaje de Emergencias en el curso de Tecnología de Objetos. Las referencias a clases y métodos sirven para orientar el estudio del proyecto. Para ensayar la demostración, usa el [ejecutable y las instrucciones del repositorio](README.md).

El recorrido propuesto empieza en la Vista, sigue la acción por los controladores, explica cómo se ordena la cola y termina con lo que se guarda en SQLite. Cada rol puede dedicar aproximadamente cuatro minutos a su parte.

## Vista e interfaz Swing

**Antes y después.** El formulario original coordinaba parte del flujo desde la propia Vista. El rediseño distingue Admisión inicial, paciente nuevo y paciente registrado. La tabla muestra la cola ya ordenada y el motivo tiene distintivos de nivel y prioridad.

**Para la demostración.** Admisión → búsqueda por DNI → alta o reingreso → cola. Contrasta el formulario editable de un paciente nuevo con la ficha bloqueada de un paciente que ya tiene una visita pendiente.

### Clases de estudio

- **Estudio completo.** `PanelIngresarPaciente`, `VentanaPrincipal` y `CampoDni`.
- **Revisión puntual.** `ListaPacientes`, `AtencionPaciente`, `BuscarPacientes` y `TemaVisual`. Traza cómo se muestran la cola, el DNI y los distintos estados de Admisión.

### Conceptos que conviene defender

- **Vista de MVC y SRP.** `PanelIngresarPaciente` captura, representa estados y delega. `TemaVisual` agrupa el estilo. La decisión sobre qué paciente es el primero pertenece al servicio.
- **Herencia, clases abstractas y sobrescritura.** `CampoDni extends JTextField` especializa un control concreto. `ModeloCola extends AbstractTableModel` aporta las filas y sus valores al contrato que conoce `JTable`.
- **Polimorfismo y lambdas.** Swing invoca `getValueAt` por el contrato de modelo de tabla. `Consumer<Formulario>` y `Function<Formulario, Map<Campo, String>>` entregan datos y errores sin acceder a JDBC.
- **Agregación en el diagrama.** `Aplicacion` crea Admisión, Cola y Pacientes y se los pasa a `VentanaPrincipal`. La ventana los organiza en tarjetas. Los campos que crea el propio formulario ilustran un vínculo de propiedad más fuerte.
- **Límite de patrones.** El renderer de celdas es un ejemplo de comportamiento intercambiable de Swing. `TemaVisual.boton` es un método estático de creación y estilo. La estrategia de prioridad del dominio corresponde a el rol de Servicios.

### Preguntas de sustentación

| Pregunta | Respuesta breve |
|---|---|
| ¿Qué información se entrega al pulsar Registrar? | Un record `Formulario` con los textos de nombre, apellidos, edad, domicilio y DNI, y el código del motivo seleccionado. |
| ¿Dónde se decide si se puede enviar? | La Vista comprueba estado y ocupación. `validar.apply` usa la función que instala `PacienteController`. El modelo y SQLite aplican sus propias validaciones y restricciones al procesar el alta. |
| ¿El contador de DNI valida la identidad? | Cuenta los caracteres del texto sin espacios a los extremos. `Validacion.dni` comprueba que sean ocho dígitos. |
| ¿Qué pasa al seleccionar una fila y pulsar Atender al primero? | La fila puede estar seleccionada visualmente. El callback de `ListaPacientes.alAtender` envía el ID del primer episodio de la lista. |
| ¿Por qué el triaje lleva texto además de color? | `IndicadorTriaje.nivel` genera un distintivo con el código T. La versión completa incluye el nombre y se acompaña con texto de ayuda. |
| ¿Dónde se decide el orden de la tabla? | `ListaPacientes` recibe un resultado ordenado y copia la lista. `getValueAt` solo produce el valor de cada columna. |
| ¿Cómo vuelve la aplicación de Atención a Cola? | `mostrarAtencion` instala `alRetroceder(this::mostrarTablaPacientes)`. La ventana cambia la tarjeta, retira el formulario y solicita actualizar la cola. |
| ¿Qué prueba el ejemplo de un paciente ya pendiente? | El controlador entrega la posición. La Vista muestra el aviso y deshabilita las opciones de reingreso para ese estado. SQLite conserva la restricción persistida. |
| ¿Para qué se agregó el panel de detalle del historial? | La tabla ofrece una vista compacta. La fila seleccionada carga un detalle desplazable con la receta completa. |
| ¿Cómo se puede cambiar el tema sin editar cada pantalla? | `TemaVisual.instalar` configura FlatLaf, tipografía y estados compartidos. Botones, diálogos y distintivos usan esos recursos comunes. |

## Controladores y arquitectura MVC

**Antes y después.** El formulario original pedía refrescar la tabla de forma directa. Ahora los servicios publican eventos y el controlador vuelve a consultar la cola. `SwingWorker` ejecuta la consulta en segundo plano y entrega el resultado en el EDT.

**Secuencia para exponer.** Vista → callback → controlador → servicio → repositorio. El servicio publica el evento después de persistir. El controlador ajusta la Vista cuando recibe el resultado.

### Clases de estudio

- **Estudio completo.** `PacienteController`, `TriajeController`, `AtencionController`, `EjecutorSwing` y `EventosTriaje`.
- **Revisión puntual.** `Aplicacion` para ver cómo se conectan las capas. Usa `ControladoresSwingTest` para explicar el refresco de la Vista en el EDT.

### Conceptos que conviene defender

- **MVC y SRP.** Un controlador coordina una operación, sus estados y mensajes. `EjecutorSwing` reutiliza el manejo de hilos y excepciones. El servicio aplica las reglas y el repositorio persiste.
- **Observer.** `EventosTriaje` guarda un conjunto de suscriptores en una `CopyOnWriteArrayList`. Los servicios publican después de volver del repositorio. `TriajeController` y `PacienteController` responden al evento y coordinan cambios de interfaz a través del EDT.
- **Command funcional.** La lambda `Callable` encapsula la operación y sus argumentos. `EjecutorSwing` la invoca y el servicio ejecuta el caso de uso.
- **Template Method en Swing.** `SwingWorker` define el ciclo. La subclase anónima sobrescribe `doInBackground` y `done`. Es una aplicación del ciclo del framework.
- **Genéricos, varianza y excepciones.** `Callable<? extends T>` produce un valor compatible con `T` y `Consumer<? super T>` puede recibirlo desde un tipo más general. `ExecutionException` da acceso a la causa del fallo. Los contadores de consulta evitan publicar resultados que llegaron tarde.

### Preguntas de sustentación

| Pregunta | Respuesta breve |
|---|---|
| ¿Dónde se une el botón con el controlador? | El constructor de `PacienteController` llama a `ingreso.alEnviar(this::ingresar)`. La Vista guarda esa función y la invoca al aceptar un formulario válido. |
| ¿Qué diferencia hay entre evento de botón y evento de dominio? | El botón solicita una acción. Por ejemplo, `EPISODIO_ENCOLADO` comunica que el servicio ya terminó el ingreso persistido. |
| ¿Por qué el controlador de cola ignora `PACIENTE_REGISTRADO`? | El alta también emite `EPISODIO_ENCOLADO`. La cola cambia por el episodio y así se evita consultar dos veces por el mismo ingreso. |
| ¿Qué se ejecuta fuera del EDT? | La operación del comando en `doInBackground`, como consultar o escribir mediante los servicios. `done` entrega los resultados a Swing. |
| ¿Dónde se ve Command? | En la tarea `Callable` que captura el formulario. `EjecutorSwing` la invoca y el servicio realiza la operación. |
| ¿Dónde se ve Template Method? | En el ciclo establecido por `SwingWorker`. El proyecto sobrescribe los puntos de extensión `doInBackground` y `done`. |
| ¿Cómo evita mostrar una búsqueda antigua? | `PacienteController` incrementa `consultaFicha` y aplica solo el resultado de la solicitud vigente. `TriajeController` usa un contador equivalente para la cola. |
| ¿Qué ocurre si la primera fila cambia a mitad del clic? | Se consulta por el ID visible, se refresca la cola si hay discrepancia y, si hay un nuevo primero, se pregunta si se desea abrir. Al aceptar se valida otra vez. |
| ¿Qué ocurre si falla el guardado de atención? | El callback de error retorna el panel a estado editable y muestra un diálogo. Conserva los campos. La integridad de los datos depende de las condiciones y la transacción del repositorio. |
| ¿Cómo comprueba la prueba que la actualización es segura para Swing? | Registra listeners del modelo y del callback, y verifica `SwingUtilities.isEventDispatchThread()` cuando se ejecutan. |

## Servicios y estructuras de datos

**Antes y después.** La suma de nivel, prioridad y hora permitía que la hora dominara el resultado. Hoy la comparación se hace por nivel, prioridad dentro del nivel, llegada completa e ID. El servicio también verifica el ID antes de abrir la atención.

**Diagrama para explicar.** El servicio consulta los episodios pendientes mediante un repositorio y los entrega a `ColaAtencion`. El adaptador construye el Treap con un comparador inyectado y devuelve una lista en orden.

### Clases de estudio

- **Estudio completo.** `ServicioTriaje`, `PrioridadTriaje`, `ColaAtencion`, `ColaAtencionTreap` y `LinkedList`.
- **Revisión puntual.** `Treap`, `BTree` y la prueba de ordenamiento de `FlujoSQLiteTest`. Explica el uso de cada estructura y los casos de desempate.

### Conceptos que conviene defender

| Principio o concepto | Ejemplo que debe defender |
|---|---|
| **SRP** | `GestorPacientes` reunía búsqueda, cola e historial. Hoy `ServicioPacientes` concentra consulta, `ServicioTriaje` ingreso y orden, y `ServicioAtencion` apertura y cierre. |
| **OCP** | El adaptador acepta un comparador por constructor. Cambiar el criterio dentro del contrato evita reescribir Treap y `ServicioTriaje`. Añadir niveles requeriría revisar catálogo y representación. |
| **LSP** | La lista propia cumple el contrato `Iterable<T>`. El iterador agotado lanza la excepción esperada. `ColaAtencionTreap` cumple el contrato de `ColaAtencion` al devolver una lista ordenada según el comparador inyectado. |
| **ISP** | El servicio usa contratos pequeños. `ColaAtencion` expone ordenamiento. `AtencionRepository` agrupa lectura y cierre, aunque la consulta de ficha solo usa lectura. |
| **DIP** | `ServicioTriaje` recibe repositorios, `ColaAtencion` y `Clock`. `Aplicacion` selecciona las implementaciones concretas. |
| **Genéricos, varianza y composición** | `Comparator<? super PacienteTriaje>` permite un comparador de un tipo más general. `Iterable<? extends PacienteTriaje>` expresa un productor. Como `PacienteTriaje` es un record final, esta última firma ilustra el límite superior del tipo. `Treap`, `BTree` y `LinkedList` poseen sus nodos. |

### Preguntas de sustentación

| Pregunta | Respuesta breve |
|---|---|
| ¿Cómo se ordenan los pendientes? | Nivel de triaje, prioridad interna, fecha y hora completa, y finalmente ID. Son comparaciones consecutivas. |
| ¿Por qué el cálculo anterior podía dar un resultado inconsistente? | Sumaba rangos que se superponían. Un nivel de mayor prioridad clínica podía obtener un entero mayor y quedar debajo en la prioridad de la raíz. |
| ¿Qué diferencia hay entre la prioridad clínica y la del nodo Treap? | La primera forma parte de la clave que ordena visitas. La prioridad aleatoria del nodo sirve para equilibrar el árbol. |
| ¿Qué papel cumple `ColaAtencionTreap`? | Adapta inserción y recorrido del Treap al contrato `ordenar` que consume el servicio. |
| ¿Qué pasa si dos episodios tienen la misma clasificación y hora? | Se desempata por ID. El adaptador incorpora ese desempate aunque le pasen otro comparador más general. |
| ¿Cuál es la fuente de los pendientes tras reiniciar? | SQLite. Cada consulta toma los episodios pendientes y el adaptador vuelve a ordenar una instantánea. |
| ¿Dónde se aplica DIP? | `ServicioTriaje` declara contratos y reloj en el constructor. `Aplicacion` instala JDBC, la cola y su comparador. |
| ¿Qué demuestra `? super` en las pruebas? | Un `Comparator<Number>` se usa con un `Treap<Integer>`. Un comparador que sabe comparar números puede comparar enteros. |
| ¿Qué cambió al agregar al final de la lista enlazada? | El puntero `cola` permite enlazar directamente. El original recorría desde la cabeza para encontrar el último nodo. |
| ¿Qué comprueba el test cuando se intenta abrir un ID que no es el primero? | El servicio comprueba el ID actual y rechaza abrir otro episodio que no esté primero. Una prueba de integración separada verifica que al guardar siga cerrándose la consulta que ya estaba abierta. |

## Modelo y persistencia SQLite

**Antes y después.** El paciente original permitía cambiar su DNI y exponía su lista de historial. Ahora el DNI es estable y textual. SQLite conserva los episodios y atenciones, y la consulta devuelve un historial que el consumidor no puede modificar.

**Relaciones para explicar.** Un paciente puede tener varias visitas. Cada visita puede tener una atención. Al cerrarla, el cambio de estado y el registro de atención se confirman en una transacción. El historial se consulta por DNI.

### Clases de estudio

- **Estudio completo.** `Paciente`, `PacienteTriaje`, `Registro`, `TriajeSQLite` y `AtencionesSQLite`.
- **Revisión puntual.** `BaseSQLite`, `PacientesSQLite` y las interfaces de repositorio. Usa `FlujoSQLiteTest` para explicar el historial tras reabrir, la reversión y el cierre concurrente.

### Conceptos que conviene defender

- **Encapsulamiento, identidad y validación.** `Paciente` es `final` y sus campos son privados y finales. `equals`, `hashCode` y `compareTo` usan el DNI. Las validaciones de `Paciente` y los records son independientes de los avisos del formulario. `Paciente.java` · `Validacion.java`
- **Asociaciones y cardinalidad.** `PacienteTriaje` contiene referencias a `Paciente` y `Motivo`. `Registro` referencia a `PacienteTriaje`. En SQLite, un paciente puede tener varias visitas y cada visita puede tener como máximo una atención. `atenciones.episodio_id` es PK y FK a la vez. La asociación en el modelo se expresa con campos y componentes de records. `PacienteTriaje.java` · `Registro.java` · `BaseSQLite.java`
- **Repository e interfaces.** Las consultas y escrituras se exponen en contratos con nombres del dominio. `AtencionesSQLite` implementa `AtencionRepository`, que es el tipo declarado por el servicio. Aquí conviene seguir una llamada desde el servicio hasta una sentencia parametrizada. `AtencionRepository.java` · `AtencionesSQLite.java`
- **Genéricos y lambdas.** `Optional<Paciente>` representa un paciente que puede estar ausente. `List<Registro>` tipa los resultados. `BaseSQLite` recibe una `OperacionSQL<T>`, que las implementaciones pasan con una lambda. `PreparedStatement` separa las instrucciones SQL de sus valores. `PacientesSQLite.java` · `BaseSQLite.java`
- **Persistencia y manejo de errores.** El índice único parcial permite solo una visita pendiente por DNI y deja disponibles las visitas posteriores. Una transacción revierte ante una excepción SQL o de ejecución. Las consultas que fallan por una excepción SQL producen `PersistenciaException`. Los tests prueban reversión de alta y atención, reapertura y cierre concurrente único. `BaseSQLite.java` · `BaseSQLite.java` · `FlujoSQLiteTest.java` · `FlujoSQLiteTest.java` · `FlujoSQLiteTest.java`

### Preguntas de sustentación

| Pregunta | Respuesta breve |
|---|---|
| ¿Por qué el DNI es texto? | Es un identificador de ocho dígitos. El tipo `String` conserva ceros iniciales y respeta la validación del dominio y la columna `TEXT` de SQLite. |
| ¿Qué pasa si dos instancias de `Paciente` tienen el mismo DNI, aunque su nombre sea diferente? | `equals` devuelve verdadero, `compareTo` devuelve cero y ambas generan el mismo hash. El DNI define la identidad. |
| ¿Qué distingue al episodio de la atención? | El episodio representa una llegada y su clasificación. `Registro` referencia ese episodio y añade inicio, fin, afección y receta. |
| ¿Qué estado tiene la visita mientras el formulario de atención está abierto? | Conserva `EN_ESPERA`. Pasa a `ATENDIDO` tras el guardado confirmado. |
| ¿Qué impide que un DNI tenga dos visitas en espera? | El índice único parcial sobre `episodios(dni)` se aplica a `EN_ESPERA`. La inserción sin efecto se comunica como operación inválida. |
| ¿Qué impide que dos instancias guarden la misma atención? | El `UPDATE` exige una visita pendiente y una fila afectada. La PK de `atenciones` añade unicidad por ID de episodio. Hay una prueba con dos instancias. |
| ¿Qué observa la persona usuaria si falla el `INSERT` de la atención después del `UPDATE`? | Se revierte el cambio de estado. La visita sigue en espera y el historial aún no contiene esa atención. |
| ¿Cómo se ordena el historial? | SQLite ordena por fin descendente y después por ID descendente. El formato de fecha de precisión fija conserva el orden cronológico al comparar texto. |
| ¿Qué gana el servicio al depender de `AtencionRepository`? | Puede pedir historial y cierre con los tipos del dominio. La apertura de conexiones JDBC y el SQL pertenecen a la implementación. |
| ¿Qué pasa si se intenta guardar un inicio anterior a la llegada? | `Registro` rechaza las fechas inválidas. El `UPDATE` también compara el inicio con la llegada almacenada antes de modificar la visita. |

## Demostración en equipo

1. Abrir la aplicación e identificar los estados de Admisión. Registrar un paciente ficticio.
2. Incorporar otra visita con mayor urgencia y comprobar qué paciente queda primero.
3. Abrir la atención de una visita, completarla y guardar. Mostrar cómo cambia la cola.
4. Buscar por DNI y revisar la atención guardada. Cerrar y volver a abrir la aplicación para comprobar que el historial se conserva.

Todos deben poder distinguir el DNI, que identifica al paciente, del ID que identifica una visita. La visita queda `EN_ESPERA` mientras se rellena el formulario. Pasa a `ATENDIDO` al confirmar el guardado.
