# Guía de estudio del equipo · Sistema de Triaje Clínico

**Base de estudio.** Código actual de `sistema-triaje-local`, con la Parte 1 en `a2d2809` y el rediseño de la Parte 1.1 en el árbol de trabajo. Los fragmentos históricos provienen del commit original `37587aa` y usan la numeración de líneas del clon histórico. [Contexto para la exposición](CONTEXTO_EXPOSICION.md) · [Informe de refactorización](INFORME_REFACTORIZACION.md)

**Orden propuesto para Canva.** Romina Giuliana Camargo Hilachoque abre desde la Vista. José León Enrique Hatches Curo sigue la acción a través de MVC. José Manuel Morocco Saico explica la prioridad y los servicios. Paola Adamari Mayta Quispe completa el recorrido con las entidades, SQLite y el historial. Una distribución inicial de **cuatro minutos por persona** da dieciséis minutos de exposición técnica. Los títulos se pueden usar como secciones de Canva.

**Cómo estudiar.** *Completo* significa seguir el archivo de principio a fin y entender sus decisiones. *Complementario* significa leer solo los métodos indicados y rastrear su invocación. Cada persona elige dos fragmentos y un diagrama para presentar. Los demás quedan como respaldo para preguntas. Las referencias a diagramas apuntan al PlantUML que ya existe en el contexto de exposición.

## Romina Giuliana Camargo Hilachoque · Vista, interfaz gráfica y rediseño

### 1. Responsabilidad principal

Explica qué pasa desde que alguien escribe un DNI hasta que la Vista entrega un formulario o muestra el estado de la cola. Su parte técnica es defender los **estados de Admisión, los callbacks, la navegación y la proyección de datos a la tabla**. Usa las capturas para demostrar cambios de comportamiento visual, como el DNI bloqueado en reingreso y el botón deshabilitado si hay una visita pendiente.

### 2. Archivos que debe estudiar

| Ruta exacta del archivo | Clase | Métodos importantes | Qué debe comprender | Prioridad de estudio |
|---|---|---|---|---|
| [`src/main/java/interfaz/PanelIngresarPaciente.java`](src/main/java/interfaz/PanelIngresarPaciente.java#L25) | `PanelIngresarPaciente` | `alBuscar`, `alEnviar`, `alValidar`, `mostrarNuevo`, `mostrarPaciente`, `formulario`, `enviar`, `actualizar`, `mostrarClasificacion` | Estados inicial, nuevo y registrado. Datos editables, campos bloqueados, validación delegada y motivo convertido a código. | Completo |
| [`src/main/java/interfaz/VentanaPrincipal.java`](src/main/java/interfaz/VentanaPrincipal.java#L22) | `VentanaPrincipal` | constructor, `mostrar`, `mostrarAtencion`, `mostrarTablaPacientes`, `mostrarCantidadEnCola` | Uso de `CardLayout`, selección de la sección activa, menú compartido y retiro del formulario de atención al cambiar de pantalla. | Completo |
| [`src/main/java/interfaz/CampoDni.java`](src/main/java/interfaz/CampoDni.java#L9) | `CampoDni` | constructor, `bloquear`, `instalarContador` | Especialización de `JTextField`, contador, foco y presentación de un campo bloqueado. | Completo |
| [`src/main/java/interfaz/TemaVisual.java`](src/main/java/interfaz/TemaVisual.java#L48) | `TemaVisual` | `instalar`, `boton`, `prepararTabla` | FlatLaf, Inter, paleta, bordes, foco, estado deshabilitado y estilo compartido. | Complementario |
| [`src/main/java/interfaz/IndicadorTriaje.java`](src/main/java/interfaz/IndicadorTriaje.java#L29) | `IndicadorTriaje` | `nivel`, `prioridad`, `clasificacion` | Traducción visual de un nivel ya calculado. Texto, color y distintivo de prioridad. | Complementario |
| [`src/main/java/interfaz/ListaPacientes.java`](src/main/java/interfaz/ListaPacientes.java#L83) | `ListaPacientes`, `ModeloCola`, `CeldaCola` | `alAtender`, `mostrarEpisodios`, `getValueAt`, `getTableCellRendererComponent` | Copia de pendientes, valores de celda, renderizado y clic sobre el primero. | Complementario |
| [`src/main/java/interfaz/BuscarPacientes.java`](src/main/java/interfaz/BuscarPacientes.java) | `BuscarPacientes` | `mostrarFicha`, `historial`, `mostrarDetalle` | Selección de una fila para mostrar la receta completa en un panel desplazable. | Complementario |
| [`src/test/java/controlador/ControladoresSwingTest.java`](src/test/java/controlador/ControladoresSwingTest.java#L44) | `ControladoresSwingTest` | `actualizaColaEFichaEnEdtYEnviaElIdDelPrimerEpisodio` | Para esta parte, ubicar el clic en el botón y comprobar el ID entregado y el botón deshabilitado al quedar vacía la cola. José León explica el EDT. | Complementario |

En los constructores largos, sigue el montaje por secciones. Dedica la lectura detallada al modo de Admisión, los callbacks, el contador de DNI y la navegación. Usa las coordenadas y los estilos para ubicar los componentes.

### 3. Métodos y fragmentos para explicar

| Método | Entrada y salida | Invocador | Qué hace, dependencias y utilidad |
|---|---|---|---|
| [`enviar()`](src/main/java/interfaz/PanelIngresarPaciente.java#L288) | Sin parámetros. `void`. | Listener de Registrar/Agregar y acción de los campos de texto del formulario. | Rechaza envíos en estados bloqueados. Construye el record con `formulario()`, actualiza el feedback y ejecuta `guardar.accept` si la función `validar` devuelve un mapa vacío. Demuestra MVC y callbacks. |
| [`actualizar()`](src/main/java/interfaz/PanelIngresarPaciente.java#L296) | Sin parámetros. `void`. | Cambios del formulario, estado de búsqueda, resultado de identidad y posición pendiente. | Proyecta estado, ocupación y posición a los controles. Usa el mapa de errores del controlador, `CampoDni.bloquear`, `mostrarMensajes` y `mostrarClasificacion`. Demuestra SRP en la presentación. |
| [`bloquear(boolean bloqueado)`](src/main/java/interfaz/CampoDni.java#L24) | Indicador booleano. `void`. | `PanelIngresarPaciente.actualizar`. | Invoca `setEditable` del campo Swing, cambia el fondo y alterna contador e icono de candado. Demuestra herencia y encapsulamiento de estilo. |
| [`mostrar(Seccion seccion)`](src/main/java/interfaz/VentanaPrincipal.java#L150) | Sección a mostrar. `void`. | Menú y métodos `mostrarAtencion` y `mostrarTablaPacientes`. | Muestra la tarjeta, vincula Atención a la opción Cola del menú y retira el panel de atención cuando se abandona. Demuestra navegación y relación entre objetos de presentación. |
| [`getValueAt(int fila, int columna)`](src/main/java/interfaz/ListaPacientes.java#L154) | Índices de fila y columna. `Object` con el valor de celda. | `JTable` a través de `AbstractTableModel`. | Proyecta el episodio de esa fila a orden, paciente, motivo, triaje, prioridad o fecha formateada. El renderer se encarga de presentarlo. Demuestra clase abstracta, sobrescritura y polimorfismo de Swing. |

**Fragmento de entrada para la diapositiva.** Señala el guard y la última línea. El dato viaja como un `Formulario` y el callback conecta a la Vista con el controlador.

**Actual ·** [`src/main/java/interfaz/PanelIngresarPaciente.java`](src/main/java/interfaz/PanelIngresarPaciente.java#L288), líneas 288–294.

```java
    private void enviar() {
        if (estado == Estado.INICIAL || ocupado || posicion > 0) return;
        revisados.addAll(EnumSet.allOf(Campo.class));
        Formulario formulario = formulario();
        actualizar();
        if (validar.apply(formulario).isEmpty()) guardar.accept(formulario);
    }
```

**Fragmento para preguntas sobre tablas.** El orden viene de la lista recibida. El valor mostrado se deriva del episodio existente.

**Actual ·** [`src/main/java/interfaz/ListaPacientes.java`](src/main/java/interfaz/ListaPacientes.java#L153), líneas 153–166.

```java
        @Override
        public Object getValueAt(int fila, int columna) {
            var visita = episodios.get(fila);
            var paciente = visita.paciente();
            return switch (columna) {
                case 0 -> fila + 1;
                case 1 -> paciente.getNombre() + " " + paciente.getApellidos();
                case 2 -> visita.motivo().descripcion();
                case 3 -> "T" + visita.triaje() + " " + IndicadorTriaje.nombre(visita.triaje());
                case 4 -> "P" + visita.prioridad();
                case 5 -> FECHA.format(visita.llegada());
                default -> throw new IndexOutOfBoundsException(columna);
            };
        }
```

### 4. Conceptos del curso

- **Vista de MVC y SRP.** `PanelIngresarPaciente` captura, representa estados y delega. `TemaVisual` agrupa el estilo. La decisión sobre qué paciente es el primero pertenece al servicio.
- **Herencia, clases abstractas y sobrescritura.** `CampoDni extends JTextField` especializa un control concreto. `ModeloCola extends AbstractTableModel` aporta las filas y sus valores al contrato que conoce `JTable`.
- **Polimorfismo y lambdas.** Swing invoca `getValueAt` por el contrato de modelo de tabla. `Consumer<Formulario>` y `Function<Formulario, Map<Campo, String>>` entregan datos y errores sin acceder a JDBC.
- **Agregación en el diagrama.** `Aplicacion` crea Admisión, Cola y Pacientes y se los pasa a `VentanaPrincipal`. La ventana los organiza en tarjetas. Los campos que crea el propio formulario ilustran un vínculo de propiedad más fuerte.
- **Límite de patrones.** El renderer de celdas es un ejemplo de comportamiento intercambiable de Swing. `TemaVisual.boton` es un método estático de creación y estilo. La estrategia de prioridad del dominio corresponde a José Manuel Morocco Saico.

### 5. Comparación antes y después

El formulario original ocultaba o mostraba los campos en bloque. El rediseño conserva a la vista los pasos y distingue identificación, carga, edición, lectura y visita pendiente. Esto explica por qué una captura de Admisión actual muestra información adicional incluso con una base intacta.

**Original, commit `37587aa` ·** `interfaz/PanelIngresarPaciente.java`, líneas 216–230.

```java
    private void setCamposVisibles(boolean visible) {
        labelNombre.setVisible(visible);
        campoNombre.setVisible(visible);
        labelApellido.setVisible(visible);
        campoApellido.setVisible(visible);
        labelEdad.setVisible(visible);
        campoEdad.setVisible(visible);
        labelDomicilio.setVisible(visible);
        campoDomicilio.setVisible(visible);
        labelDniFormulario.setVisible(visible);
        campoDni.setVisible(visible);
        labelMotivo.setVisible(visible);
        comboMotivo.setVisible(visible);
        botonRegistrar.setVisible(visible);
    }
```

**Actual ·** [`src/main/java/interfaz/PanelIngresarPaciente.java`](src/main/java/interfaz/PanelIngresarPaciente.java#L296), líneas 296–309.

```java
    private void actualizar() {
        if (reconfigurando) return;
        boolean inicial = estado == Estado.INICIAL;
        boolean nuevo = estado == Estado.NUEVO;
        dni.bloquear(!inicial);
        dni.setEnabled(!ocupado);
        buscar.setVisible(inicial);
        buscar.setEnabled(!ocupado);
        buscar.setText(ocupado && inicial ? "Buscando…" : "Buscar");
        icono(buscar, ocupado && inicial ? "loader-circle" : "search", true);
        estadoIdentidad.setVisible(!inicial);
        estadoIdentidad.setText(nuevo ? "Paciente nuevo" : "Paciente registrado");
        estadoIdentidad.setBackground(nuevo ? LECTURA : SELECCION);
        estadoIdentidad.setForeground(nuevo ? SECUNDARIO : MARCA);
```

### 6. Diagramas asignados

| Diagrama existente | Qué debe preparar |
|---|---|
| [Flujo de ingreso a historial](CONTEXTO_EXPOSICION.md#L1700) | **Principal.** Seguir la interacción hasta la cola. Señalar DNI inválido, confirmación de alta y aviso de visita pendiente. |
| [Clases simplificadas](CONTEXTO_EXPOSICION.md#L1451) | **Apoyo.** Identificar `PanelIngresarPaciente` y su callback. José Manuel expone las relaciones de servicio y estrategia en su turno. |

**Comparación visual.** Usar [anterior-ingreso.png](../outputs/triaje-exposicion/capturas/anterior-ingreso.png) y [02-admision.png](../outputs/triaje-exposicion/capturas/02-admision.png). Mostrar [07-admision-pendiente.png](../outputs/triaje-exposicion/capturas/07-admision-pendiente.png) para defender el estado bloqueado.

### 7. Participación en Canva

- **«La aplicación y el recorrido del usuario»**. Una frase sobre el propósito y una sobre las mejoras. Mostrar Admisión antes y después.
- **«Estados del formulario y componentes Swing»**. Mostrar el guard de `enviar()`, el distintivo textual y por qué los datos se pueden presentar sin recalcular prioridad en la Vista.
- **Transición a José León Enrique Hatches Curo.** «La Vista ya tiene el formulario y entrega sus datos por un callback. José León mostrará cómo esa acción se transforma en una operación del sistema y cómo su resultado regresa a la interfaz».

### 8. Preguntas de sustentación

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

### 9. Orden recomendado de estudio

1. Comparar las capturas de Admisión y enumerar sus estados.
2. Leer `PanelIngresarPaciente` desde la creación de controles hasta `enviar` y `actualizar`. Abrir `CampoDni` al encontrar `bloquear`.
3. Seguir en `VentanaPrincipal` el cambio Admisión → Cola → Atención → Cola.
4. Revisar `ListaPacientes.getValueAt`, `IndicadorTriaje.nivel` y la parte del test que activa el botón de la cola. Ensayar con un estado inicial y otro de visita pendiente.

## José León Enrique Hatches Curo · Controladores, MVC y procesamiento asíncrono

### 1. Responsabilidad principal

Explica cómo se enlazan los paneles y los servicios y en qué hilo ocurre cada paso. Usa el alta como recorrido principal y el cambio de primera posición como defensa técnica. Debe poder distinguir el **evento de interfaz** de un **evento de dominio** emitido después de persistir.

### 2. Archivos que debe estudiar

| Ruta exacta del archivo | Clase | Métodos importantes | Qué debe comprender | Prioridad de estudio |
|---|---|---|---|---|
| [`src/main/java/controlador/PacienteController.java`](src/main/java/controlador/PacienteController.java#L31) | `PacienteController` | constructor, `buscarParaIngreso`, `ingresar`, `mostrarFicha`, `actualizarPendiente` | Enlace de callbacks, alta frente a reingreso, solicitudes en segundo plano y descarte de resultados antiguos. | Completo |
| [`src/main/java/controlador/TriajeController.java`](src/main/java/controlador/TriajeController.java#L29) | `TriajeController` | constructor, `actualizar`, `mostrarCola`, `atender`, `confirmarNuevaPrimera` | Suscripción, progreso, comparación de IDs, total, discrepancia de la primera fila y revalidación al confirmar. | Completo |
| [`src/main/java/controlador/AtencionController.java`](src/main/java/controlador/AtencionController.java#L19) | `AtencionController` | `mostrar`, `guardar` | Crea el panel con una consulta concreta. Coordina validación, guardado, éxito, error y regreso a la cola. | Completo |
| [`src/main/java/controlador/EjecutorSwing.java`](src/main/java/controlador/EjecutorSwing.java#L18) | `EjecutorSwing` | `ejecutar`, `doInBackground`, `done`, `enEdt`, `mensaje` | Command funcional, ciclo de `SwingWorker`, manejo de excepciones y actualización segura del EDT. | Completo |
| [`src/main/java/servicio/EventosTriaje.java`](src/main/java/servicio/EventosTriaje.java#L9) | `EventosTriaje` | `suscribir`, `publicar` | Tipos de evento, almacenamiento de observadores y aislamiento de errores de suscriptores. | Completo |
| [`src/main/java/app/Aplicacion.java`](src/main/java/app/Aplicacion.java#L38) | `Aplicacion` | `main`, bloque `SwingUtilities.invokeLater` | Punto donde se crean dependencias y se pasan `controladorAtencion::mostrar` y `ventana::mostrarCantidadEnCola`. | Complementario |
| [`src/main/java/servicio/ServicioAtencion.java`](src/main/java/servicio/ServicioAtencion.java#L32) | `ServicioAtencion` | `abrir`, `finalizar` | Cómo se conserva la consulta original y cuándo se publica `ATENCION_FINALIZADA`. Paola explica la transacción. | Complementario |
| [`src/test/java/controlador/ControladoresSwingTest.java`](src/test/java/controlador/ControladoresSwingTest.java#L44) | `ControladoresSwingTest` | `actualizaColaEFichaEnEdtYEnviaElIdDelPrimerEpisodio` | Leer la suscripción de prueba, la espera de cambios y las aserciones sobre el EDT y los resultados en las vistas. | Complementario |

### 3. Métodos y fragmentos para explicar

| Método | Entrada y salida | Invocador | Qué hace, dependencias y utilidad |
|---|---|---|---|
| [`ingresar(Formulario formulario)`](src/main/java/controlador/PacienteController.java#L99) | Datos de Admisión. `void`. | `PanelIngresarPaciente.enviar` por el callback enlazado en el constructor. | Activa estado ocupado y pasa un `Callable` a `EjecutorSwing`. Según `altaNueva`, invoca `ServicioTriaje.registrar` o `encolar`. En éxito limpia y confirma. En error desbloquea y muestra el mensaje. |
| [`actualizar()`](src/main/java/controlador/TriajeController.java#L43) | Sin parámetros. `void`. | Arranque, menú Cola, observador de eventos y recuperación ante error al abrir. | Ejecuta `triaje::pendientes`. Guarda una versión de solicitud y pinta solo la respuesta vigente. Usa `mostrarCola` para actualizar panel y contador. |
| [`atender(long id, boolean confirmar)`](src/main/java/controlador/TriajeController.java#L70) | ID del episodio visible e indicador de confirmación. `void`. | Callback de `ListaPacientes` o `confirmarNuevaPrimera`. | Consulta `seleccionarSiguiente(id)` en segundo plano. Si el ID quedó viejo, obtiene la cola actual. Tras confirmación vuelve a comprobar el ID y abre vía `abrirAtencion.accept`. |
| [`ejecutar(Callable, Consumer, Consumer)`](src/main/java/controlador/EjecutorSwing.java#L18) | Una tarea que produce `T`, callback de éxito y callback de error. `void`. | Los tres controladores. | Crea un `SwingWorker<T, Void>`. `doInBackground` llama al comando. `done` obtiene el resultado y decide el callback en el EDT. Conserva el estado de interrupción cuando corresponde. |
| [`guardar(AtencionPaciente, Consulta, String, String)`](src/main/java/controlador/AtencionController.java#L30) | Panel, consulta abierta, afección y receta. `void`. | Listener `alGuardar` que se configura en `mostrar`. | Muestra validación, espera a `ServicioAtencion.finalizar` y confirma o restaura los controles. Usa la consulta capturada en el callback. |

**Fragmento para el alta.** Identifica dónde se construye el comando y cuáles son las dos ramas del servicio. Lee a continuación las líneas 110–116 para seguir la confirmación.

**Actual ·** [`src/main/java/controlador/PacienteController.java`](src/main/java/controlador/PacienteController.java#L99), líneas 99–109.

```java
    private void ingresar(PanelIngresarPaciente.Formulario formulario) {
        boolean nuevo = altaNueva;
        ingreso.mostrarOcupado(true);
        EjecutorSwing.ejecutar(() -> {
            if (nuevo) {
                triaje.registrar(formulario.nombre(), formulario.apellidos(), formulario.edad(),
                        formulario.domicilio(), formulario.dni(), formulario.motivo());
            } else {
                triaje.encolar(formulario.dni(), formulario.motivo());
            }
            return nuevo ? "Paciente registrado y agregado a la cola." : "Paciente agregado a la cola.";
```

**Fragmento para explicar el hilo.** La lambda se ejecuta mediante `call()`. `SwingWorker` aporta el ciclo de ejecución. El callback de resultado está en `done()`.

**Actual ·** [`src/main/java/controlador/EjecutorSwing.java`](src/main/java/controlador/EjecutorSwing.java#L18), líneas 18–26.

```java
    static <T> void ejecutar(Callable<? extends T> comando, Consumer<? super T> exito, Consumer<String> error) {
        new SwingWorker<T, Void>() {
            @Override
            protected T doInBackground() throws Exception {
                return comando.call();
            }

            @Override
            protected void done() {
```

### 4. Conceptos del curso

- **MVC y SRP.** Un controlador coordina una operación, sus estados y mensajes. `EjecutorSwing` reutiliza el manejo de hilos y excepciones. El servicio aplica las reglas y el repositorio persiste.
- **Observer.** `EventosTriaje` guarda un conjunto de suscriptores en una `CopyOnWriteArrayList`. Los servicios publican después de volver del repositorio. `TriajeController` y `PacienteController` responden al evento y coordinan cambios de interfaz a través del EDT.
- **Command funcional.** La lambda `Callable` encapsula la operación y sus argumentos. `EjecutorSwing` la invoca y el servicio ejecuta el caso de uso.
- **Template Method en Swing.** `SwingWorker` define el ciclo. La subclase anónima sobrescribe `doInBackground` y `done`. Es una aplicación del ciclo del framework.
- **Genéricos, varianza y excepciones.** `Callable<? extends T>` produce un valor compatible con `T` y `Consumer<? super T>` puede recibirlo desde un tipo más general. `ExecutionException` da acceso a la causa del fallo. Los contadores de consulta evitan publicar resultados que llegaron tarde.

### 5. Comparación antes y después

El panel original creaba la visita y pedía a otro panel que refrescara. Ahora el encolado pasa por el caso de uso y la tabla se actualiza por suscripción. Esto evita que Admisión conozca el componente de Cola como dependencia directa para refrescarlo.

**Original, commit `37587aa` ·** `interfaz/PanelIngresarPaciente.java`, líneas 280–286.

```java
            PacienteTriaje pt = new PacienteTriaje(paciente, motivo, LocalTime.now());
            gestor.evaluarPaciente(pt);

            // Refrescar la tabla de pacientes si la instancia está disponible
            if (listaPacientes != null) {
                listaPacientes.refrescarTabla();
            }
```

**Actual ·** [`src/main/java/controlador/TriajeController.java`](src/main/java/controlador/TriajeController.java#L35), líneas 35–49.

```java
        vista.alAtender(id -> atender(id, primeroPorConfirmar == id));
        eventos.suscribir(evento -> {
            if (evento.tipo() != EventosTriaje.Tipo.PACIENTE_REGISTRADO) {
                EjecutorSwing.enEdt(this::actualizar);
            }
        });
    }

    public void actualizar() {
        long solicitud = ++consultaCola;
        EjecutorSwing.ejecutar(triaje::pendientes, pendientes -> {
            if (solicitud == consultaCola) mostrarCola(pendientes);
        }, mensaje -> {
            if (solicitud == consultaCola) Dialogos.advertir(vista, mensaje);
        });
```

### 6. Diagramas asignados

| Diagrama existente | Qué debe preparar |
|---|---|
| [Arquitectura MVC](CONTEXTO_EXPOSICION.md#L207) | **Principal.** Señalar callback de la Vista, controlador, servicio, repositorio y respuesta. |
| [Secuencia de alta](CONTEXTO_EXPOSICION.md#L1490) · [Secuencia de apertura de atención](CONTEXTO_EXPOSICION.md#L1594) | **Propios.** Exponer el alta como línea principal. Preparar la confirmación del nuevo primero para preguntas o demostración. |
| [Observer](CONTEXTO_EXPOSICION.md#L419) · [Command funcional](CONTEXTO_EXPOSICION.md#L493) · [Template Method de Swing](CONTEXTO_EXPOSICION.md#L653) | **Apoyo.** En Canva se puede elegir Observer y mencionar Command y Template Method sobre el mismo fragmento del ejecutor. |

**Evidencia de pruebas.** Usa la [prueba de controladores Swing](src/test/java/controlador/ControladoresSwingTest.java#L44) para explicar qué se observa al actuar fuera del EDT y comprobar la reacción de la Vista. El resultado registrado es una ejecución exitosa de esta suite.

### 7. Participación en Canva

- **«MVC con un alta real»**. Trazar la secuencia desde el callback hasta el resultado. Mostrar en el diagrama dónde entra el modelo.
- **«Eventos y trabajo en segundo plano»**. Distinguir `call()`, `done()` y los suscriptores que actualizan la cola. Usar el caso de cambio de primera posición si se pregunta cómo se evita abrir la visita equivocada.
- **Transición a José Manuel Morocco Saico.** «Cuando la cola cambia, el controlador vuelve a pedir la lista priorizada. José Manuel explicará quién decide ese orden, cómo se compara cada visita y dónde interviene el Treap».

### 8. Preguntas de sustentación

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

### 9. Orden recomendado de estudio

1. Abrir el bloque de composición en `Aplicacion.main` y seguir el callback `alEnviar` hasta `PacienteController.ingresar`.
2. Leer `EjecutorSwing` completo. Dibujar el paso del EDT a segundo plano y el regreso a `done`.
3. Seguir `ServicioTriaje` al publicar, `EventosTriaje` al notificar y `TriajeController.actualizar` al reaccionar.
4. Revisar `atender`, la reconfirmación y `AtencionController.guardar`. Ensayar con el test de primera posición y actualización en el EDT.

## José Manuel Morocco Saico · Servicios, SOLID, patrones y estructuras

### 1. Responsabilidad principal

Defiende cómo **el servicio obtiene los pendientes, ordena la cola y valida el primer episodio**. Su ejemplo central corrige las prioridades superpuestas del sistema original. Relaciona ese cambio con Strategy, Adapter y SOLID, y explica por qué se conservaron el Treap, el B-Tree y la lista enlazada.

### 2. Archivos que debe estudiar

| Ruta exacta del archivo | Clase | Métodos importantes | Qué debe comprender | Prioridad de estudio |
|---|---|---|---|---|
| [`src/main/java/servicio/ServicioTriaje.java`](src/main/java/servicio/ServicioTriaje.java#L21) | `ServicioTriaje` | constructor, `registrar`, `encolar`, `ingresar`, `pendientes`, `posicionPendiente`, `seleccionarSiguiente` | Límites del caso de uso. Validación, catálogo, `Clock` inyectado y separación de repositorio, cola y notificación. | Completo |
| [`src/main/java/servicio/PrioridadTriaje.java`](src/main/java/servicio/PrioridadTriaje.java#L6) | `PrioridadTriaje` | Constante `POR_URGENCIA` y cadena de comparación. | Orden lexicográfico por nivel, prioridad, llegada completa e ID. | Completo |
| [`src/main/java/servicio/ColaAtencion.java`](src/main/java/servicio/ColaAtencion.java) | `ColaAtencion` | `ordenar` | Contrato consumido por el servicio y uso de `? extends`. | Completo |
| [`src/main/java/servicio/ColaAtencionTreap.java`](src/main/java/servicio/ColaAtencionTreap.java#L13) | `ColaAtencionTreap` | constructor, `ordenar` | Comparador inyectado, desempate por ID, adaptación de una consulta en lista ordenada e inmutable. | Completo |
| [`src/main/java/estructuras/linkedlist/LinkedList.java`](src/main/java/estructuras/linkedlist/LinkedList.java#L7) | `LinkedList` | `agregarAlFinal`, `eliminar`, `iterator`, `hasNext`, `next` | Composición con nodos, puntero de cola, genéricos y contrato Iterator. Paola muestra su uso en el historial persistido. | Completo |
| [`src/main/java/estructuras/treap/Treap.java`](src/main/java/estructuras/treap/Treap.java#L53) y [`src/main/java/estructuras/treap/NodoTreap.java`](src/main/java/estructuras/treap/NodoTreap.java) | `Treap`, `NodoTreap` | constructor, `obtenerProximo`, `eliminar`, `recorrerEnOrden` y campo `prioridad` del nodo. | Diferenciar comparación de claves y balanceo aleatorio. Ubicar el mínimo por la izquierda y la eliminación por clave. | Complementario |
| [`src/main/java/estructuras/btree/BTree.java`](src/main/java/estructuras/btree/BTree.java#L26) | `BTree` | `buscarPorClave` y ubicación de `insert` y `remove` | Búsqueda mediante función de comparación y razón para mantener el índice. Revisar las aserciones de orden y borrado. | Complementario |
| [`src/main/java/servicio/ServicioPacientes.java`](src/main/java/servicio/ServicioPacientes.java#L27) y [`src/main/java/servicio/ServicioAtencion.java`](src/main/java/servicio/ServicioAtencion.java#L32) | `ServicioPacientes`, `ServicioAtencion` | `buscarFicha`, `abrir`, `finalizar` | Comparar sus responsabilidades con las de `ServicioTriaje` para la síntesis de SOLID. | Complementario |
| [`src/test/java/estructuras/EstructurasTest.java`](src/test/java/estructuras/EstructurasTest.java#L24) y [`src/test/java/servicio/FlujoSQLiteTest.java`](src/test/java/servicio/FlujoSQLiteTest.java#L99) | `EstructurasTest`, `FlujoSQLiteTest` | pruebas de B-Tree, Treap y lista. `ordenaPorNivelPrioridadFechaCompletaYDesempataPorId`. | Identificar las aserciones que demuestran el recorrido, la eliminación por clave y los cuatro criterios de orden. | Complementario |

### 3. Métodos y fragmentos para explicar

| Método o elemento | Entrada y salida | Invocador o consumidor | Qué hace, dependencias y utilidad |
|---|---|---|---|
| [`ingresar(Paciente paciente, boolean nuevo, Integer codigo)`](src/main/java/servicio/ServicioTriaje.java#L44) | Paciente construido o recuperado, indicador de alta y código de motivo. `void`. | `registrar` y `encolar`. | Comprueba el motivo contra el catálogo, obtiene la llegada del reloj, escribe por el repositorio e informa a `EventosTriaje` cuando termina el repositorio. Es el punto común para alta y reingreso. |
| [`pendientes()`](src/main/java/servicio/ServicioTriaje.java#L55) | Sin parámetros. `List<PacienteTriaje>`. | `TriajeController.actualizar`, `posicionPendiente` y `seleccionarSiguiente`. | Lee la instantánea persistida con `TriajeRepository.pendientes` y la entrega a `ColaAtencion.ordenar`. Ilustra DIP, repositorio y adaptación. |
| [`seleccionarSiguiente(long id)`](src/main/java/servicio/ServicioTriaje.java#L70) | ID que se desea abrir. Devuelve `PacienteTriaje` o lanza `OperacionInvalidaException`. | `TriajeController.atender`. | Relee la cola ordenada y verifica que ese ID siga primero. Valida la apertura de atención. |
| [`POR_URGENCIA`](src/main/java/servicio/PrioridadTriaje.java#L7) | El comparador recibe dos episodios y devuelve un entero negativo, cero o positivo según el orden. | `Aplicacion` lo inyecta a `ColaAtencionTreap`. El Treap lo usa indirectamente. | Compara los campos en cadena. Ante igualdad de un campo, aplica el siguiente. Ilustra Strategy y OCP. |
| [`ordenar(Iterable<? extends PacienteTriaje> pendientes)`](src/main/java/servicio/ColaAtencionTreap.java#L20) | Iterable de episodios. `List<PacienteTriaje>` inmutable. | `ServicioTriaje.pendientes`. | Instancia el Treap, inserta la instantánea, recorre en orden y copia. Demuestra Adapter, interfaces y lambdas. |
| [`iterator()`](src/main/java/estructuras/linkedlist/LinkedList.java#L60) | Sin parámetros. `Iterator<T>`. | `forEach` durante la lectura de historial y las pruebas de la lista. | Crea un cursor sobre la cabeza, avanza según el enlace a siguiente y lanza `NoSuchElementException` al agotarse. Implementa Iterator y el contrato de `Iterable`. |

**Fragmento de Adapter.** Sigue el repositorio hasta `pendientes()`, y desde ese resultado hasta el recorrido en orden del árbol.

**Actual ·** [`src/main/java/servicio/ColaAtencionTreap.java`](src/main/java/servicio/ColaAtencionTreap.java#L19), líneas 19–26.

```java
    @Override
    public List<PacienteTriaje> ordenar(Iterable<? extends PacienteTriaje> pendientes) {
        var cola = new Treap<PacienteTriaje>(criterio);
        pendientes.forEach(cola::insertar);
        var resultado = new ArrayList<PacienteTriaje>();
        cola.recorrerEnOrden(resultado::add);
        return List.copyOf(resultado);
    }
```

**Fragmento de Iterator.** `hasNext` y `next` exponen el recorrido. Los nodos quedan dentro de la estructura.

**Actual ·** [`src/main/java/estructuras/linkedlist/LinkedList.java`](src/main/java/estructuras/linkedlist/LinkedList.java#L64), líneas 64–76.

```java
            @Override
            public boolean hasNext() {
                return actual != null;
            }

            @Override
            public T next() {
                if (!hasNext()) {
                    throw new NoSuchElementException();
                }
                T dato = actual.dato;
                actual = actual.siguiente;
                return dato;
```

### 4. Conceptos del curso

| Principio o concepto | Ejemplo que debe defender |
|---|---|
| **SRP** | `GestorPacientes` reunía búsqueda, cola e historial. Hoy `ServicioPacientes` concentra consulta, `ServicioTriaje` ingreso y orden, y `ServicioAtencion` apertura y cierre. |
| **OCP** | El adaptador acepta un comparador por constructor. Cambiar el criterio dentro del contrato evita reescribir Treap y `ServicioTriaje`. Añadir niveles requeriría revisar catálogo y representación. |
| **LSP** | La lista propia cumple el contrato `Iterable<T>`. El iterador agotado lanza la excepción esperada. `ColaAtencionTreap` cumple el contrato de `ColaAtencion` al devolver una lista ordenada según el comparador inyectado. |
| **ISP** | El servicio usa contratos pequeños. `ColaAtencion` expone ordenamiento. `AtencionRepository` agrupa lectura y cierre, aunque la consulta de ficha solo usa lectura. |
| **DIP** | `ServicioTriaje` recibe repositorios, `ColaAtencion` y `Clock`. `Aplicacion` selecciona las implementaciones concretas. |
| **Genéricos, varianza y composición** | `Comparator<? super PacienteTriaje>` permite un comparador de un tipo más general. `Iterable<? extends PacienteTriaje>` expresa un productor. Como `PacienteTriaje` es un record final, esta última firma ilustra el límite superior del tipo. `Treap`, `BTree` y `LinkedList` poseen sus nodos. |

### 5. Comparación antes y después

En el original, la hora podía sobrepasar la distancia numérica entre dos niveles y el Treap tenía otra clave para el recorrido de la tabla. En el actual cada campo tiene su propia comparación. Durante la exposición, muestra el cálculo de **T1/P9 a las 23:59 = 4259** y **T2/P1 a las 00:59 = 2159** en la fórmula anterior. Después señala que el comparador actual resuelve el nivel antes de consultar la hora.

**Original, commit `37587aa` ·** `gestores/GestorPacientes.java`, líneas 34–40.

```java
        // Calcular prioridad y orden
        int hora = pacienteTriaje.getHoraLlegada().getHour() * 100 + pacienteTriaje.getHoraLlegada().getMinute();
        int prioridad = pacienteTriaje.getTriaje() * 1000 + pacienteTriaje.getPrioridad() * 100 + hora;
        int orden = pacienteTriaje.getTriaje() * 10000 + hora;
        
        // insertamos al paciente
        this.colaAtencion.insertar(pacienteTriaje, prioridad, orden);
```

**Actual ·** [`src/main/java/servicio/PrioridadTriaje.java`](src/main/java/servicio/PrioridadTriaje.java#L6), líneas 6–11.

```java
public final class PrioridadTriaje {
    public static final Comparator<PacienteTriaje> POR_URGENCIA =
            Comparator.comparingInt(PacienteTriaje::triaje)
                    .thenComparingInt(PacienteTriaje::prioridad)
                    .thenComparing(PacienteTriaje::llegada)
                    .thenComparingLong(PacienteTriaje::id);
```

El Treap actual usa una prioridad aleatoria para balancearse. `ColaAtencionTreap` reconstruye una consulta ordenada. La atención efectiva se cierra por ID y DNI en SQLite, parte que explica Paola.

### 6. Diagramas asignados

| Diagrama existente | Qué debe preparar |
|---|---|
| [Strategy](CONTEXTO_EXPOSICION.md#L459) · [Adapter](CONTEXTO_EXPOSICION.md#L530) | **Principales.** Señalar quién inyecta el comparador, dónde se construye el Treap y qué contrato ve el servicio. |
| [Iterator](CONTEXTO_EXPOSICION.md#L612) | **Apoyo.** Mostrar el cursor y la propiedad de los nodos. |
| [Clases simplificadas](CONTEXTO_EXPOSICION.md#L1451) | **Apoyo.** Mostrar el tramo servicio → contrato → adaptador → estructura. |

**Evidencia de pruebas.** Las [ocho ejecuciones de estructuras](src/test/java/estructuras/EstructurasTest.java#L24) incluyen cinco variantes de orden del B-Tree. La [prueba de prioridad](src/test/java/servicio/FlujoSQLiteTest.java#L99) fija horas, incluye dos llegadas iguales y demuestra que los IDs siguen siendo distintos aunque otro criterio solo compare niveles.

### 7. Participación en Canva

- **«Cómo decide el sistema a quién atender primero»**. Mostrar el ejemplo aritmético anterior, el comparador actual y la revalidación de ID.
- **«Servicios, patrones y estructuras»**. Usar el adaptador para conectar Strategy, OCP y DIP. Mencionar el índice B-Tree y la lista enlazada ubicándolos en sus casos de uso. Dejar la enumeración completa de SOLID como respaldo.
- **Transición a Paola Adamari Mayta Quispe.** «El servicio valida el episodio que está primero. Cuando se guarda la atención, hay que actualizar esa visita exacta y conservar el resultado. Paola mostrará cómo se protege esa operación en SQLite».

### 8. Preguntas de sustentación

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

### 9. Orden recomendado de estudio

1. Comparar la fórmula de `GestorPacientes` con `PrioridadTriaje` y calcular el ejemplo de dos niveles.
2. Pasar por `ServicioTriaje.pendientes`, `ColaAtencion`, `ColaAtencionTreap.ordenar` y el recorrido del Treap.
3. Revisar `seleccionarSiguiente`, el test de tiempos iguales y la separación de servicios. Relacionar cada punto con SOLID.
4. Revisar el índice B-Tree y la lista enlazada con sus tests. Ensayar la explicación de Strategy, Adapter e Iterator en una frase por patrón.

## Paola Adamari Mayta Quispe · Modelo, relaciones, SQLite y repositorios

### 1. Responsabilidad principal

Dominar el ciclo de vida de los datos. Explicar cómo se identifica a una persona por DNI, cómo cada llegada crea un episodio, cómo su cierre genera una atención y cómo se recupera el historial al volver a abrir la aplicación. Su caso de sustentación es el **guardado del episodio abierto**, incluso si otra visita ya ocupa la primera posición. Muestra la consistencia de las dos escrituras y el resultado de reabrir la base.

### 2. Archivos que debe estudiar

| Ruta exacta del archivo | Clase | Métodos importantes | Qué debe comprender | Prioridad de estudio |
|---|---|---|---|---|
| [`src/main/java/objetos/Paciente.java`](src/main/java/objetos/Paciente.java#L3) | `Paciente` | Constructor, `getDni`, `compareTo`, `equals`, `hashCode` | DNI textual de ocho dígitos, campos privados finales e identidad coherente por DNI. | Completo |
| [`src/main/java/objetos/PacienteTriaje.java`](src/main/java/objetos/PacienteTriaje.java#L6) | `PacienteTriaje` | Constructor compacto, `id()`, `paciente()`, `motivo()`, `estado()` | Una visita enlaza paciente y motivo. Entender ID, clasificación, llegada y dos estados. | Completo |
| [`src/main/java/objetos/Registro.java`](src/main/java/objetos/Registro.java#L6) | `Registro` | Constructor compacto, `episodio()`, `inicio()`, `fin()` | Una atención referencia un episodio, incluye afección y receta y valida el orden de fechas. | Completo |
| [`src/main/java/persistencia/TriajeSQLite.java`](src/main/java/persistencia/TriajeSQLite.java#L52) | `TriajeSQLite` | `ingresar`, `registrarPaciente`, `pendientes` | Alta transaccional, reutilización del paciente existente y protección frente a visitas pendientes duplicadas. | Completo |
| [`src/main/java/persistencia/AtencionesSQLite.java`](src/main/java/persistencia/AtencionesSQLite.java#L19) | `AtencionesSQLite` | `historial`, `finalizar` | Consulta por DNI, reconstrucción de registros y cierre atómico por ID de episodio. | Completo |
| [`src/main/java/repositorio/PacienteRepository.java`](src/main/java/repositorio/PacienteRepository.java), [`src/main/java/repositorio/TriajeRepository.java`](src/main/java/repositorio/TriajeRepository.java), [`src/main/java/repositorio/AtencionRepository.java`](src/main/java/repositorio/AtencionRepository.java) | Interfaces de repositorio | `buscar`, `ingresar`, `pendientes`, `historial`, `finalizar` | Identificar los contratos que consumen los servicios y sus implementaciones SQLite. | Complementario |
| [`src/main/java/persistencia/BaseSQLite.java`](src/main/java/persistencia/BaseSQLite.java#L26), [`src/main/java/persistencia/FilasSQLite.java`](src/main/java/persistencia/FilasSQLite.java#L11), [`src/main/java/persistencia/PacientesSQLite.java`](src/main/java/persistencia/PacientesSQLite.java#L17) | `BaseSQLite`, `FilasSQLite`, `PacientesSQLite` | `conectar`, `transaccion`, DDL, `episodio`, `buscar` | Claves foráneas activas, `commit` y `rollback`, formato de fecha y lectura de pacientes confirmados hacia el índice B-Tree. | Complementario |
| [`src/main/java/objetos/Validacion.java`](src/main/java/objetos/Validacion.java#L16), [`src/main/java/servicio/ServicioPacientes.java`](src/main/java/servicio/ServicioPacientes.java#L31), [`src/main/java/servicio/ServicioAtencion.java`](src/main/java/servicio/ServicioAtencion.java#L36) | `Validacion`, `ServicioPacientes`, `ServicioAtencion` | `dni`, `edad`, `buscarFicha`, `finalizar` | Rastrear la entrada hasta el repositorio y el regreso de una ficha con su historial. | Complementario |
| [`src/test/java/servicio/FlujoSQLiteTest.java`](src/test/java/servicio/FlujoSQLiteTest.java#L59) | `FlujoSQLiteTest` | [`altaBusquedaIdentidadYValidacionesDelModelo`](src/test/java/servicio/FlujoSQLiteTest.java#L59), [`finalizaElEpisodioAbiertoAunqueCambieElPrimeroYPersisteTrasReabrir`](src/test/java/servicio/FlujoSQLiteTest.java#L123), [`sqliteRevierteAltaYAtencionCuandoFallaLaSegundaEscritura`](src/test/java/servicio/FlujoSQLiteTest.java#L167), [`dosInstanciasSoloPuedenCerrarUnaVezElMismoEpisodio`](src/test/java/servicio/FlujoSQLiteTest.java#L209) | Concentrarse en los `assert` de identidad, persistencia, reversión y cierre único. | Complementario |

### 3. Métodos y fragmentos para explicar

| Método | Entrada y salida | Quién lo invoca y qué utiliza | Concepto y papel en el sistema |
|---|---|---|---|
| [`Paciente(...)`](src/main/java/objetos/Paciente.java#L10) y [`compareTo / equals / hashCode`](src/main/java/objetos/Paciente.java#L39) | El constructor recibe nombre, apellidos, edad entera, domicilio y DNI textual. Los métodos de identidad devuelven `int`, `boolean` e `int`, respectivamente. | `ServicioTriaje.registrar` y `FilasSQLite.paciente` construyen la entidad. El constructor usa `Validacion`. `Comparable<Paciente>` define cómo ordenar las instancias. | Encapsulamiento e identidad. Dos instancias con el mismo DNI representan a la misma persona para el modelo y tienen el mismo código hash. |
| [`Registro(...)`](src/main/java/objetos/Registro.java#L8) | Recibe episodio, inicio, fin, afección y receta. Verifica que los datos formen un registro válido antes de construirlo. | `ServicioAtencion.finalizar` lo crea al guardar. `AtencionesSQLite.historial` lo reconstruye con `FilasSQLite.episodio` y las columnas de atención. | Asociación y consistencia del modelo. Garantiza llegada ≤ inicio ≤ fin y textos obligatorios. |
| [`ingresar`](src/main/java/persistencia/TriajeSQLite.java#L52) | Recibe paciente, indicador de paciente nuevo, motivo y llegada. Devuelve `void`. | `ServicioTriaje.ingresar` llama al contrato `TriajeRepository`. La implementación usa `BaseSQLite.transaccion`, `registrarPaciente` si procede y un `PreparedStatement` para la visita. | Repository y atomicidad. Con paciente nuevo, persona y visita se confirman juntas. |
| [`finalizar`](src/main/java/persistencia/AtencionesSQLite.java#L44) | Recibe un `Registro` y devuelve `void`. Si la visita ya no es válida para cerrar, lanza `OperacionInvalidaException`. | `ServicioAtencion.finalizar` invoca `AtencionRepository.finalizar`. La implementación ejecuta una actualización y una inserción en `BaseSQLite.transaccion`. | El cierre se vincula al episodio seleccionado y es atómico. El orden de la cola puede cambiar mientras se rellena el formulario. |
| [`historial`](src/main/java/persistencia/AtencionesSQLite.java#L19) | Recibe DNI y devuelve una `List<Registro>` no modificable, ordenada de más reciente a más antigua por fin y con desempate por ID descendente. | `ServicioPacientes.buscarFicha` llama al repositorio. Usa `FilasSQLite.episodio`, una `LinkedList<Registro>` intermedia y `List.copyOf`. | Asociación entre episodios y atenciones. Devuelve una vista de los resultados de la consulta para mostrar la ficha. |
| [`transaccion`](src/main/java/persistencia/BaseSQLite.java#L50) | Recibe una `OperacionSQL<T>` y devuelve su resultado genérico `T` al confirmar. Si falla la operación, revierte y propaga el error. | La usan los repositorios que escriben y `inicializar`. Ejecuta el callback con `consultar` y una conexión JDBC. | Interfaz funcional, genéricos y manejo de excepciones. Reutiliza el mismo manejo transaccional para distintas escrituras. |

**Actual ·** [`src/main/java/objetos/PacienteTriaje.java`](src/main/java/objetos/PacienteTriaje.java#L6), líneas 6–18.

```java
public record PacienteTriaje(long id, Paciente paciente, Motivo motivo, int triaje, int prioridad,
                             LocalDateTime llegada, Estado estado) {
    public enum Estado { EN_ESPERA, ATENDIDO }

    public PacienteTriaje {
        if (id <= 0 || triaje < 1 || triaje > 5 || prioridad <= 0) {
            throw new OperacionInvalidaException("El episodio tiene una identificación o clasificación inválida.");
        }
        Validacion.requerido(paciente, "El episodio requiere un paciente.");
        Validacion.requerido(motivo, "El episodio requiere un motivo.");
        Validacion.requerido(llegada, "El episodio requiere una fecha de llegada.");
        Validacion.requerido(estado, "El episodio requiere un estado.");
    }
```

El episodio guarda sus propios nivel, prioridad y llegada y referencia a un paciente y un motivo. `Estado` tiene únicamente `EN_ESPERA` y `ATENDIDO`. Construir un episodio con ID no positivo o clasificación fuera del dominio falla antes de usar el objeto.

**Actual ·** [`src/main/java/persistencia/AtencionesSQLite.java`](src/main/java/persistencia/AtencionesSQLite.java#L44), líneas 44–66.

```java
    public void finalizar(Registro registro) {
        base.transaccion(conexion -> {
            try (var episodio = conexion.prepareStatement("""
                    UPDATE episodios SET estado = 'ATENDIDO'
                    WHERE id = ? AND dni = ? AND estado = 'EN_ESPERA' AND llegada <= ?
                    """);
                 var atencion = conexion.prepareStatement("""
                    INSERT INTO atenciones(episodio_id, inicio, fin, enfermedad, receta) VALUES (?, ?, ?, ?, ?)
                    """)) {
                String inicio = registro.inicio().format(FilasSQLite.FECHA);
                episodio.setLong(1, registro.episodio().id());
                episodio.setString(2, registro.episodio().paciente().getDni());
                episodio.setString(3, inicio);
                if (episodio.executeUpdate() != 1) {
                    throw new OperacionInvalidaException("El episodio ya no está pendiente de atención o su fecha de inicio es inválida.");
                }

                atencion.setLong(1, registro.episodio().id());
                atencion.setString(2, inicio);
                atencion.setString(3, registro.fin().format(FilasSQLite.FECHA));
                atencion.setString(4, registro.enfermedad());
                atencion.setString(5, registro.receta());
                atencion.executeUpdate();
```

La actualización identifica la visita por ID y DNI, exige que siga en espera y comprueba que su llegada sea anterior o igual al inicio. Solo si afecta exactamente a una fila se ejecuta la inserción de la atención. El cambio de estado y la atención quedan confirmados juntos. Si falla la inserción, el `rollback` revierte el cambio de estado.

### 4. Conceptos del curso

- **Encapsulamiento, identidad y validación.** `Paciente` es `final` y sus campos son privados y finales. `equals`, `hashCode` y `compareTo` usan el DNI. Las validaciones de `Paciente` y los records son independientes de los avisos del formulario. [`src/main/java/objetos/Paciente.java`](src/main/java/objetos/Paciente.java#L3) · [`src/main/java/objetos/Validacion.java`](src/main/java/objetos/Validacion.java#L16)
- **Asociaciones y cardinalidad.** `PacienteTriaje` contiene referencias a `Paciente` y `Motivo`. `Registro` referencia a `PacienteTriaje`. En SQLite, un paciente puede tener varias visitas y cada visita puede tener como máximo una atención. `atenciones.episodio_id` es PK y FK a la vez. La asociación en el modelo se expresa con campos y componentes de records. [`src/main/java/objetos/PacienteTriaje.java`](src/main/java/objetos/PacienteTriaje.java#L6) · [`src/main/java/objetos/Registro.java`](src/main/java/objetos/Registro.java#L6) · [`src/main/java/persistencia/BaseSQLite.java`](src/main/java/persistencia/BaseSQLite.java#L97)
- **Repository e interfaces.** Las consultas y escrituras se exponen en contratos con nombres del dominio. `AtencionesSQLite` implementa `AtencionRepository`, que es el tipo declarado por el servicio. Aquí conviene seguir una llamada desde el servicio hasta una sentencia parametrizada. [`src/main/java/repositorio/AtencionRepository.java`](src/main/java/repositorio/AtencionRepository.java) · [`src/main/java/persistencia/AtencionesSQLite.java`](src/main/java/persistencia/AtencionesSQLite.java#L11)
- **Genéricos y lambdas.** `Optional<Paciente>` representa un paciente que puede estar ausente. `List<Registro>` tipa los resultados. `BaseSQLite` recibe una `OperacionSQL<T>`, que las implementaciones pasan con una lambda. `PreparedStatement` separa las instrucciones SQL de sus valores. [`src/main/java/persistencia/PacientesSQLite.java`](src/main/java/persistencia/PacientesSQLite.java#L17) · [`src/main/java/persistencia/BaseSQLite.java`](src/main/java/persistencia/BaseSQLite.java#L42)
- **Persistencia y manejo de errores.** El índice único parcial permite solo una visita pendiente por DNI y deja disponibles las visitas posteriores. Una transacción revierte ante una excepción SQL o de ejecución. Las consultas que fallan por una excepción SQL producen `PersistenciaException`. Los tests prueban reversión de alta y atención, reapertura y cierre concurrente único. [`src/main/java/persistencia/BaseSQLite.java`](src/main/java/persistencia/BaseSQLite.java#L50) · [`src/main/java/persistencia/BaseSQLite.java`](src/main/java/persistencia/BaseSQLite.java#L107) · [`src/test/java/servicio/FlujoSQLiteTest.java`](src/test/java/servicio/FlujoSQLiteTest.java#L123) · [`src/test/java/servicio/FlujoSQLiteTest.java`](src/test/java/servicio/FlujoSQLiteTest.java#L167) · [`src/test/java/servicio/FlujoSQLiteTest.java`](src/test/java/servicio/FlujoSQLiteTest.java#L209)

### 5. Comparación antes y después

**Original, commit `37587aa` ·** `objetos/Paciente.java`, líneas 71–82.

```java
    public void setDni (int dni) {
        this.dni = dni;
    }
    
    // Métodos para manejar el historial médico
    public void agregarRegistro (Registro registro) {
        this.historial.agregarAlInicio(registro);
    }
    
    public LinkedList<Registro> getHistorial () {
        return historial;
    }
```

La clase original permitía cambiar el DNI mediante un setter y entregaba su propia lista de historial. Un consumidor podía modificar esa lista, y la identidad del paciente podía cambiar mediante el setter.

**Actual ·** [`src/main/java/objetos/Paciente.java`](src/main/java/objetos/Paciente.java#L3), líneas 3–16.

```java
public final class Paciente implements Comparable<Paciente> {
    private final String nombre;
    private final String apellidos;
    private final int edad;
    private final String domicilio;
    private final String dni;

    public Paciente(String nombre, String apellidos, int edad, String domicilio, String dni) {
        this.nombre = Validacion.texto(nombre, "Nombre");
        this.apellidos = Validacion.texto(apellidos, "Apellidos");
        this.edad = Validacion.edad(edad);
        this.domicilio = Validacion.texto(domicilio, "Domicilio");
        this.dni = Validacion.dni(dni);
    }
```

El DNI ahora es un `String` validado que conserva los ceros iniciales. Los datos del paciente se fijan en el constructor. El historial se obtiene en una consulta por DNI y se entrega como lista no modificable. Para mostrar cómo se conservan las atenciones, unir este cambio al fragmento de `finalizar` de la sección anterior y al test de reapertura. [`src/main/java/persistencia/AtencionesSQLite.java`](src/main/java/persistencia/AtencionesSQLite.java#L19) · [`src/test/java/servicio/FlujoSQLiteTest.java`](src/test/java/servicio/FlujoSQLiteTest.java#L123)

### 6. Diagramas asignados

| Diagrama del contexto | Uso | Qué debe señalar |
|---|---|---|
| [Entidad–relación de SQLite](CONTEXTO_EXPOSICION.md#L1193) | Principal | Las cinco tablas `triajes`, `motivos`, `pacientes`, `episodios` y `atenciones`. Señalar DNI, ID de episodio, cardinalidades e índice parcial. |
| [Secuencia de finalización de la atención](CONTEXTO_EXPOSICION.md#L1647) | Sustentación | Desde el `Registro` hasta la actualización, la inserción y la confirmación. Explicar dónde se revierte si falla una parte. |
| [Secuencia de búsqueda e historial](CONTEXTO_EXPOSICION.md#L1546) | Respaldo | Seguir el DNI hasta la ficha, mostrando la consulta de historial y el orden de entrada al panel. |
| [Repository](CONTEXTO_EXPOSICION.md#L569) y [Clases generales](CONTEXTO_EXPOSICION.md#L1256) | Referencia | Revisar los contratos, entidades y relaciones de persistencia. José León recorre los controladores y José Manuel defiende el orden de la cola. |

### 7. Participación en Canva

- **«Paciente, visita y atención en SQLite»**. Mostrar las relaciones en el diagrama y enlazarlas con los records. Diferenciar DNI del paciente e ID de episodio.
- **«Qué se guarda al finalizar y cómo se recupera»**. Mostrar la condición del `UPDATE`, la inserción y una evidencia del test de reapertura o reversión. Cerrar volviendo al caso de la persona admitida al comienzo.
- **Transición a la demostración o preguntas.** «La atención de esta visita ya figura en el historial y la cola muestra únicamente las pendientes. Podemos comprobar ambos resultados con el mismo DNI».

### 8. Preguntas de sustentación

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

### 9. Orden recomendado de estudio

1. Leer `Paciente`, `PacienteTriaje` y `Registro`. Dibujar al lado las cardinalidades del diagrama de entidad–relación.
2. Revisar las interfaces y seguir `ServicioTriaje.ingresar` → `TriajeSQLite.ingresar` → `BaseSQLite.transaccion`. Señalar el índice parcial.
3. Seguir `ServicioAtencion.finalizar` → `AtencionesSQLite.finalizar` y después `ServicioPacientes.buscarFicha` → `AtencionesSQLite.historial`.
4. Practicar con los `assert` de reapertura y reversión. Poder explicar en voz alta qué filas quedan tras un cierre correcto y tras una inserción fallida.

## Resumen general del equipo

| Integrante | Responsabilidad | Archivos principales | Conceptos | Patrones | Diagramas | Secciones de exposición |
|---|---|---|---|---|---|---|
| **Romina Giuliana Camargo Hilachoque** | Vista Swing, estados y navegación del rediseño. | [`PanelIngresarPaciente.java`](src/main/java/interfaz/PanelIngresarPaciente.java#L25), [`VentanaPrincipal.java`](src/main/java/interfaz/VentanaPrincipal.java#L22), [`CampoDni.java`](src/main/java/interfaz/CampoDni.java#L9) | Composición de Swing, especialización de componentes, encapsulamiento, callbacks y renderizado. | MVC en la Vista. | [Flujo de ingreso a historial](CONTEXTO_EXPOSICION.md#L1700) y [Clases simplificadas, tramo de Vista](CONTEXTO_EXPOSICION.md#L1451). | «La aplicación y el recorrido del usuario» · «Estados del formulario y componentes Swing». |
| **José León Enrique Hatches Curo** | Controladores, eventos, procesamiento asíncrono y EDT. | [`PacienteController.java`](src/main/java/controlador/PacienteController.java#L31), [`TriajeController.java`](src/main/java/controlador/TriajeController.java#L29), [`AtencionController.java`](src/main/java/controlador/AtencionController.java#L19), [`EjecutorSwing.java`](src/main/java/controlador/EjecutorSwing.java#L18), [`EventosTriaje.java`](src/main/java/servicio/EventosTriaje.java#L9) | Contratos funcionales, varianza, manejo de excepciones, tareas y coordinación de pantallas. | MVC, Observer, Command funcional y Template Method de Swing. | [Arquitectura MVC](CONTEXTO_EXPOSICION.md#L207), [secuencia de alta](CONTEXTO_EXPOSICION.md#L1490), [secuencia de apertura](CONTEXTO_EXPOSICION.md#L1594) y diagramas de sus patrones. | «MVC con un alta real» · «Eventos y trabajo en segundo plano». |
| **José Manuel Morocco Saico** | Servicios, prioridad, estructuras y corrección de errores. | [`ServicioTriaje.java`](src/main/java/servicio/ServicioTriaje.java#L21), [`PrioridadTriaje.java`](src/main/java/servicio/PrioridadTriaje.java#L6), [`ColaAtencion.java`](src/main/java/servicio/ColaAtencion.java#L1), [`ColaAtencionTreap.java`](src/main/java/servicio/ColaAtencionTreap.java#L13), [`LinkedList.java`](src/main/java/estructuras/linkedlist/LinkedList.java#L7) | SOLID, comparadores, genéricos, composición de nodos, Treap y B-Tree. | Strategy, Adapter, Iterator. | [Strategy](CONTEXTO_EXPOSICION.md#L459), [Adapter](CONTEXTO_EXPOSICION.md#L530), [Iterator](CONTEXTO_EXPOSICION.md#L612) y [clases simplificadas, tramo de servicios](CONTEXTO_EXPOSICION.md#L1451). | «Cómo decide el sistema a quién atender primero» · «Servicios, patrones y estructuras». |
| **Paola Adamari Mayta Quispe** | Modelo, asociaciones, repositorios y consistencia en SQLite. | [`Paciente.java`](src/main/java/objetos/Paciente.java#L3), [`PacienteTriaje.java`](src/main/java/objetos/PacienteTriaje.java#L6), [`Registro.java`](src/main/java/objetos/Registro.java#L6), [`TriajeSQLite.java`](src/main/java/persistencia/TriajeSQLite.java#L52), [`AtencionesSQLite.java`](src/main/java/persistencia/AtencionesSQLite.java#L19) | Identidad, encapsulamiento, cardinalidades, restricciones SQL y atomicidad. | Repository. | [Entidad–relación](CONTEXTO_EXPOSICION.md#L1193), [secuencia de finalización](CONTEXTO_EXPOSICION.md#L1647), [secuencia de búsqueda](CONTEXTO_EXPOSICION.md#L1546) y [Repository](CONTEXTO_EXPOSICION.md#L569). | «Paciente, visita y atención en SQLite» · «Qué se guarda al finalizar y cómo se recupera». |

### Lo que los cuatro deben poder explicar

- **Propósito y flujo.** Bienvenida → Admisión por DNI → alta o reingreso → cola → atención → consulta de ficha e historial. Admisión registra la llegada y Pacientes permite consultar la ficha. [Flujo de ingreso a historial](CONTEXTO_EXPOSICION.md#L1700)
- **Arquitectura MVC.** La Vista presenta estados y recoge acciones. Los controladores traducen callbacks a operaciones y aplican los resultados en el EDT. El modelo, los servicios y los repositorios aplican las reglas y trabajan con los datos. [Arquitectura MVC](CONTEXTO_EXPOSICION.md#L207)
- **Identidad, cola y estado.** El DNI identifica al paciente y el ID a una visita. La cola ordena por nivel → prioridad → llegada completa → ID. Una visita conserva `EN_ESPERA` mientras se llena la atención y pasa a `ATENDIDO` cuando se confirma la transacción. El guardado usa el ID del formulario que se abrió. [`src/main/java/servicio/PrioridadTriaje.java`](src/main/java/servicio/PrioridadTriaje.java#L7) · [`src/main/java/persistencia/AtencionesSQLite.java`](src/main/java/persistencia/AtencionesSQLite.java#L44)
- **Mejoras que deben recordar.** Identidad y validaciones del modelo, orden y desempate corregidos, cola e historial que persisten, guardado atómico, actualización por eventos y estados del rediseño Swing. [Informe de refactorización](INFORME_REFACTORIZACION.md)
- **Reparto de la evidencia.** De las 14 ejecuciones JUnit documentadas, José Manuel explica las ocho de estructuras y la de prioridad, Paola las otras cuatro de integración SQLite y José León la prueba del ejecutor Swing con el aporte de Romina al distinguir el resultado visible. Romina presenta además los estados verificados con las capturas del JAR. [Pruebas y verificación visual en el contexto](CONTEXTO_EXPOSICION.md#L1816)
