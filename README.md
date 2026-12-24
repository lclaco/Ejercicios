# Ejercicios JAVA
## Ejercicios
### VomisTR 19 Marzo

Desarrolle una aplicación para la empresa telefónica y de internet VomisTR, que necesita gestionar las atenciones de servicio al cliente vía teléfono. Debe registrar al menos:

-	Número de ticket
-	La fecha y hora de la llamada
-	Los datos del cliente (nombre, rut, teléfono y correo electrónico como mínimo)
-	Producto afectado (fibra300, fibra600, fibra900 o Movil80G, Movil150G, Movil200G)
-	La consulta o problema
-	El estado (abierto, cerrado o derivado)
-	La solución que se entregó (necesario para cerrar el ticket)
-	Quién atendió
-	Y el especialista a quién se derivó el problema en caso que corresponda

VomisTR solicita que se entregue lo siguiente para dar por finalizado el proyecto y generar el pago:

-	Código fuente en Java dentro de Repositorio GIT 
-	Diagrama UML de clases
-	Pruebas unitarias con cobertura sobre el 90%

## Ejecución local (JDK 11+)

`javac -encoding UTF-8 -d build atencion/src/atencion/*.java`

`java -cp build atencion.Menu`

Prototipo de consola: datos en memoria y ejemplos ficticios. El enunciado contempla más gestión de tickets y cobertura de pruebas que la implementación todavía no completa.

Prueba de regresión sin dependencias, después de compilar las clases indicadas: `javac -encoding UTF-8 -cp build -d build tests/Smoke.java && java -cp build Smoke`.
