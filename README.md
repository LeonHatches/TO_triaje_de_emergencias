# Triaje de Emergencias

Simulación académica de escritorio para el curso de Tecnología de Objetos. Permite registrar y buscar pacientes por DNI, priorizar su atención en una cola, guardar la atención y consultar el historial. Usa Java Swing para la interfaz y SQLite para conservar los datos entre sesiones.

La Parte 2 incorpora reevaluación y monitoreo, varios puestos de atención, simulación de demanda y expediente clínico con exportación PDF. El informe explica cómo demostrar cada mejora y documenta las pruebas. [Informe de la Parte 2](INFORME_PARTE_2.md)

## Ejecutar la aplicación

1. Comprueba que tienes **Java 22 o posterior** con `java -version`.
2. Descarga [sistema-triaje-1.0.0-app.jar](https://github.com/LeonHatches/TO_triaje_de_emergencias/raw/refs/heads/main/sistema-triaje-1.0.0-app.jar).
3. Ejecuta este comando desde la carpeta de descarga.

```sh
java -jar sistema-triaje-1.0.0-app.jar
```

En Windows también se puede abrir con doble clic si los archivos `.jar` están asociados a un Java compatible. El ejecutable incluye sus dependencias.

## Compilar desde el código fuente

Con **JDK 22 o posterior** y **Maven 3.9 o posterior**, ejecuta estos comandos en la raíz del repositorio.

```sh
mvn verify
java -jar target/sistema-triaje-1.0.0-app.jar
```

Maven compila el proyecto, ejecuta las pruebas y genera el JAR con sus dependencias. En Windows también puedes ejecutar `Ejecutar-Triaje.cmd` después de compilar.


## Datos de demostración

En el primer arranque se carga el catálogo de motivos. La cola y el historial se guardan en `~/.sistema-triaje/triaje.sqlite`. Usa datos ficticios para la práctica. Puedes crear una base independiente con este comando.

```sh
java "-Dtriaje.db=triaje-demo.sqlite" -jar sistema-triaje-1.0.0-app.jar
```

## Exposición

La [guía de estudio](GUIA_ESTUDIO_EQUIPO.md) organiza la exposición por Vista, Controladores, Servicios y Persistencia, con preguntas técnicas para practicar.
