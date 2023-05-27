## Cypress

| Pros | Contras | 
|--------|---------|
| Es facil identificar los elementos que se quieres interactuar y programar la forma de como interactuar con estos elementos, ejempo los tipo input. | No hay soporte en las versiones actuales de cypress para utilizar el paquete de `cypress-cucumber-preprocessor` que permitia integrar las pruebas con lenguaje natural cumcumber.  | 
| La ejecucion de las pruebas es facil, cuenta con una interfaz y dashboard donde visualizar de mejor manera los issues y errores generados. |  Es fácil de que las pruebas bloqueen el programa al iniciar sesión debido a que se identifica el intento de varias veces de iniciar sesión. |
| No es requerido especificar constantemente los tiempos que cypress debe esperar para que se carge un elemento.| Se debe ejecutar muchas veces una misma prueba debido a que muchas veces termina en otra parte diferente a la ruta especificada. |