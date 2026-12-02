# Aging en la cola de triaje

La cola calcula una prioridad efectiva según el tiempo de espera. Cada 20 minutos completos, la prioridad efectiva disminuye un punto hasta llegar a P1. En el orden se compara primero el nivel de triaje y después la prioridad efectiva, la llegada y el ID. La tabla sigue mostrando la prioridad registrada del episodio.

El intervalo de 20 minutos es un parámetro experimental del prototipo académico. El punto de partida fue el commit `e7b2e4f` del repositorio local.

## Implementación y archivos

| Archivo o grupo | Método y cambio |
|---|---|
| [PrioridadTriaje.java](src/main/java/servicio/PrioridadTriaje.java) | `porUrgencia(referencia)` construye la Strategy para una referencia fija. `prioridadEfectiva(episodio, referencia)` aplica la fórmula y el mínimo de P1. |
| [ServicioTriaje.java](src/main/java/servicio/ServicioTriaje.java), [Aplicacion.java](src/main/java/app/Aplicacion.java) | `pendientes()` obtiene la hora del `Clock`. La sobrecarga `pendientes(referencia)` usa la hora que aporta el controlador. Aplicación proporciona un `ColaAtencionTreap` con el comparador de ese instante. |
| [AtencionRepository.java](src/main/java/repositorio/AtencionRepository.java), [ServicioAtencion.java](src/main/java/servicio/ServicioAtencion.java), [AtencionesSQLite.java](src/main/java/persistencia/AtencionesSQLite.java) | `asignar` pasa el reloj y la fábrica de comparadores al repositorio. Una vez iniciada la transacción, el repositorio lee la hora, obtiene el primero con el comparador de Java y comprueba el ID esperado antes del `UPDATE`. |
| [TriajeSQLite.java](src/main/java/persistencia/TriajeSQLite.java) | `pendientes(Connection)` reutiliza la misma lectura de episodios en espera desde la consulta de la cola y desde la transacción de asignación. |
| [TriajeController.java](src/main/java/controlador/TriajeController.java), [AtencionController.java](src/main/java/controlador/AtencionController.java), [VentanaPrincipal.java](src/main/java/interfaz/VentanaPrincipal.java) | El temporizador existente llama a `actualizar()` cada 30 segundos mientras la cola está visible. La misma referencia sirve para ordenar y pintar la espera. Si falla la asignación, se solicita el refresco de la cola, que conserva el aviso y la confirmación existentes cuando cambia el primero. |
| [ServicioSimulacion.java](src/main/java/servicio/ServicioSimulacion.java) | `simular` conserva las llegadas pendientes en memoria y, cuando hay puestos libres, construye el Treap con la referencia del minuto virtual de asignación. Los pacientes elegidos en ese minuto se comparan con esa misma referencia. |
| [AgingTest.java](src/test/java/servicio/AgingTest.java) y pruebas existentes | Cinco pruebas nuevas. Se adaptaron las composiciones de `ControladoresSwingTest`, `ExpedienteTest`, `FlujoSQLiteTest`, `PuestosSQLiteTest`, `ReevaluacionSQLiteTest` y `SimuladorTest`. En `FlujoSQLiteTest` se actualizó la posición esperada del episodio antiguo que alcanza P1 y se conservaron las aserciones de desempate. |

Durante cada ordenamiento, el comparador captura un `LocalDateTime` inmutable. El repositorio usa ese mismo criterio sobre los episodios leídos en la transacción `IMMEDIATE` existente. Java efectúa el cálculo en los dos flujos y SQLite conserva la precisión de llegada guardada. La asignación sigue exigiendo que el episodio esté en espera, que el puesto exista y que esté libre. La notificación Observer se publica tras confirmarse la asignación. La operación conserva sus mecanismos de `COMMIT` y `ROLLBACK`.

## Código anterior y actual

El comparador anterior usaba directamente la prioridad registrada.

```java
public static final Comparator<PacienteTriaje> POR_URGENCIA =
        Comparator.comparingInt(PacienteTriaje::triaje)
                .thenComparingInt(PacienteTriaje::prioridad)
                .thenComparing(PacienteTriaje::llegada)
                .thenComparingLong(PacienteTriaje::id);
```

El comparador actual sustituye el segundo criterio por el cálculo de Aging.

```java
public static final int INTERVALO_AGING_MINUTOS = 20;

public static Comparator<PacienteTriaje> porUrgencia(LocalDateTime referencia) {
    return Comparator.comparingInt(PacienteTriaje::triaje)
            .thenComparingInt(episodio -> prioridadEfectiva(episodio, referencia))
            .thenComparing(PacienteTriaje::llegada)
            .thenComparingLong(PacienteTriaje::id);
}

public static int prioridadEfectiva(PacienteTriaje episodio, LocalDateTime referencia) {
    long espera = Math.max(0, Duration.between(episodio.llegada(), referencia).toMinutes());
    return (int) Math.max(1, episodio.prioridad() - espera / INTERVALO_AGING_MINUTOS);
}
```

La asignación anterior duplicaba el criterio mediante `ORDER BY nivel, prioridad, llegada, id LIMIT 1`. Ahora la primera posición se determina dentro de la transacción con este bloque. El `UPDATE` siguiente conserva las condiciones de estado, fecha y puesto.

```java
LocalDateTime inicio = LocalDateTime.now(reloj);
var primero = TriajeSQLite.pendientes(conexion).stream().min(ordenPorInstante.apply(inicio));
if (primero.isEmpty() || primero.get().id() != idEsperado) {
    throw new OperacionInvalidaException("La cola cambió. Revisa quién figura primero.");
}
```

## Evaluación antes y después

Se ejecutaron el JAR base y el JAR nuevo con las mismas llegadas ficticias y un reloj controlado. Se usaron bases temporales distintas para cada variante. La primera tabla corresponde al minuto 40, con los seis episodios todavía en espera.

| Paciente | Triaje | Prioridad original | Tiempo de espera | Prioridad efectiva | Posición sin Aging | Posición con Aging |
|---|---|---|---:|---|---:|---:|
| A | T3 | P3 | 40 min | P1 | 6 | 2 |
| B | T3 | P1 | 35 min | P1 | 2 | 3 |
| C | T3 | P1 | 35 min | P1 | 3 | 4 |
| D | T3 | P2 | 15 min | P2 | 5 | 6 |
| E | T2 | P5 | 1 min | P5 | 1 | 1 |
| F | T3 | P1 | 0 min | P1 | 4 | 5 |

A llegó en el minuto 0. B y C llegaron en el minuto 5 con ID consecutivos en ese orden. D llegó en el 25, E en el 39 y F en el 40. E conserva el primer lugar por su nivel T2. Entre los T3 que empatan en P1, decide la hora de llegada. B y C empatan también en la hora, por lo que decide el ID.

### Llegadas sucesivas de mayor prioridad interna

Con un puesto, A ingresó como T3/P3 en el minuto 0. R1, R2, R3 y R4 ingresaron como T3/P1 en los minutos 10, 20, 30 y 40. Se asignó y finalizó una visita en cada instante.

| Minuto | Atendido sin Aging | Atendido con Aging |
|---:|---|---|
| 10 | R1 | R1 |
| 20 | R2 | R2 |
| 30 | R3 | R3 |
| 40 | R4 | A |

A seguía pendiente al minuto 40 en la línea base. Con Aging, alcanzó P1 y se atendió con **40 minutos de espera**. R4 quedó pendiente al cierre de ese ejercicio. Los episodios pendientes quedan fuera de las cifras de espera de quienes iniciaron atención.

### Simulador

Se reprodujo el escenario visible de la diapositiva 18 con **Llegada masiva**, 60 pacientes ficticios, 2 puestos en A y 4 en B, 2 minutos entre grupos, duraciones de 4 a 12 minutos, horizonte de 120 minutos y semilla 2026. La línea base reprodujo los valores de la diapositiva. Los dos JAR usaron el mismo catálogo y parámetros.

| Métrica | A sin Aging | A con Aging | B sin Aging | B con Aging |
|---|---:|---:|---:|---:|
| Puestos | 2 | 2 | 4 | 4 |
| Generados | 60 | 60 | 60 | 60 |
| Atendidos al cierre | 31 | 31 | 60 | 60 |
| En atención al cierre | 2 | 2 | 0 | 0 |
| En espera al cierre | 27 | 27 | 0 | 0 |
| Espera media (min) | 45,7 | 46,3 | 42,1 | 42,1 |
| Espera máxima (min) | 111,0 | 109,0 | 106,0 | 103,0 |
| Espera media T1 (min) | 9,0 | 9,0 | 2,0 | 2,0 |
| Espera media T2 (min) | 43,0 | 43,2 | 17,5 | 17,5 |
| Espera media T3 (min) | 53,4 | 53,4 | 23,9 | 23,9 |
| Espera media T4 (min) | 101,3 | 105,3 | 49,9 | 49,8 |
| Espera media T5 (min) | — | — | 84,5 | 84,8 |

La espera es el tiempo entre llegada e inicio para quienes iniciaron atención dentro del horizonte. Incluye a quienes seguían en atención al cierre y excluye a quienes seguían pendientes. En B, el promedio sin redondear pasó de 42,0500 a 42,1000. En A, el promedio aumentó aunque bajó el máximo observado. Cambiaron las curvas de A y B, con picos de 52 y 46 pendientes respectivamente en ambas versiones. Al repetir el ensayo con **Demanda habitual** y los demás parámetros iguales, las métricas medidas coincidieron entre versiones.

Para reproducirlo, ejecuta el escenario anterior en la aplicación base y en la actual. Para repetir los casos controlados y los límites, ejecuta `mvn -Dtest=AgingTest test`. La prueba del simulador usa una carga pequeña de nueve pacientes y verifica una espera máxima de 40 minutos con Aging.

## Verificación y límites

| Ejecución | Pruebas | Fallos | Errores | Omitidas |
|---|---:|---:|---:|---:|
| `mvn verify` antes del cambio | 25 | 0 | 0 | 0 |
| `mvn verify` con Aging | 30 | 0 | 0 | 0 |

Las pruebas cubren el instante inmediatamente anterior, igual y posterior a los minutos 20 y 40. También verifican el mínimo P1, el orden por nivel, los desempates, el rechazo de un ID desactualizado al pasar el umbral, dos asignaciones simultáneas y la prioridad registrada después de reabrir SQLite. Una verificación adicional en Swing adelantó el reloj al umbral, dejó actuar el temporizador existente y comprobó que la fila cambió de posición mientras mostraba P2.

Aging mitiga la inanición **dentro de un mismo nivel**. Una llegada de un nivel más urgente sigue teniendo precedencia y puede prolongar la espera de otros niveles. El promedio de espera puede subir o bajar según la carga y las atenciones observadas. La cola visible refleja el último refresco y la asignación vuelve a comprobar su orden en el instante de la transacción.

## Diapositivas que requieren actualización

### 9 · SOLID y Repository: asignar sin duplicar

**Anterior.** El recorte de `ServicioAtencion.asignar()` pasa `puesto, idEsperado, LocalDateTime.now(reloj)` al repositorio.

**Reemplazo exacto del recorte.**

```java
public PuestoAtencion asignar(int puesto, long idEsperado) {
    var asignacion = atenciones.asignar(
        puesto, idEsperado, reloj, PrioridadTriaje::porUrgencia);
    eventos.publicar(EventosTriaje.Tipo.ATENCION_ASIGNADA,
        asignacion.episodio().paciente().getDni());
    return asignacion;
}
```

El repositorio recibe el reloj y la estrategia para fijar la hora dentro de la transacción.

### 14 · Strategy: reutilizar el criterio de urgencia

**Anterior.** El rótulo es «PrioridadTriaje.java · POR_URGENCIA», el recorte usa `.thenComparingInt(PacienteTriaje::prioridad)` y la fila 02 de la tabla dice «Prioridad interna».

**Reemplazos exactos.** Usa «PrioridadTriaje.java · porUrgencia()» como rótulo y «Prioridad efectiva (Aging)» en la fila 02. Sustituye el recorte por este método.

```java
public static Comparator<PacienteTriaje> porUrgencia(LocalDateTime referencia) {
    return Comparator.comparingInt(PacienteTriaje::triaje)
            .thenComparingInt(episodio -> prioridadEfectiva(episodio, referencia))
            .thenComparing(PacienteTriaje::llegada)
            .thenComparingLong(PacienteTriaje::id);
}
```

La posición depende de la espera en el instante capturado por la Strategy.

### 17 · El motor avanza por eventos virtuales

**Anterior.** El paso «Llegadas» dice «Insertar en Treap».

**Reemplazo exacto.** «Registrar pendientes».

Las llegadas se guardan en el conjunto de pendientes. El Treap se construye en la fase de asignación, con el comparador correspondiente al minuto virtual.

### 18 · Resultados: comparación de escenarios

**Anterior.** La tabla de demanda masiva muestra, entre otros valores, 45,7 min de media y 111,0 de máximo en A y 106,0 de máximo en B. El gráfico muestra las dos curvas de la versión base.

**Reemplazos exactos.** Sustituye la captura izquierda por [la tabla actual](../outputs/triaje-aging/tabla-simulador.png) y la derecha por [el gráfico actual](../outputs/triaje-aging/grafico-simulador.png). Conservan la configuración de la diapositiva. La tabla completa se transcribe en el apartado **Simulador**.

![Tabla real del simulador con Aging](../outputs/triaje-aging/tabla-simulador.png)

![Curvas reales del simulador con Aging](../outputs/triaje-aging/grafico-simulador.png)

Las mediciones de espera y ambas trayectorias corresponden a un orden distinto dentro de cada nivel.

### 23 · Resultados de la implementación

| Anterior | Reemplazo exacto |
|---|---|
| «25» y «25 aprobadas» en la tarjeta JUnit | «30» y «30 aprobadas» |
| «67» y «60 implementación · 7 pruebas» en la tarjeta Java | «68» y «60 implementación · 8 pruebas» |
| «JUnit: 25 pruebas, 0 fallos, 0 errores y 0 omisiones.» | «JUnit: 30 pruebas, 0 fallos, 0 errores y 0 omisiones.» |

**Anterior en la captura de la terminal.** `Tests run: 25, Failures: 0, Errors: 0, Skipped: 0`, `BUILD SUCCESS` y `Total time: 21.320 s`.

**Reemplazo exacto de la captura.** Salida de la ejecución final de Maven.

```text
[INFO] Tests run: 30, Failures: 0, Errors: 0, Skipped: 0
[INFO] BUILD SUCCESS
[INFO] Total time:  20.656 s
```

La suite agregó cinco casos en un archivo de prueba. El recuento se verificó sobre `src/main/java` y `src/test/java`.
