## Cypress

| Pros | Contras | 
|--------|---------|
| Es facil identificar los elementos que se quieres interactuar y programar la forma de como interactuar con estos elementos, ejempo los tipo input. | No hay soporte en las versiones actuales de cypress para utilizar el paquete de `cypress-cucumber-preprocessor` que permitia integrar las pruebas con lenguaje natural cumcumber.  | 
| La ejecucion de las pruebas es facil, cuenta con una interfaz y dashboard donde visualizar de mejor manera los issues y errores generados. | Es más difícil el seleccionar un elemento que no posee un id estable, muchos ids de los elementos cambian sus numeros en cada aprtura de la aplicación por lo que seleccionarlos para poder usarlos es más difícil.  |
| No es requerido especificar constantemente los tiempos que cypress debe esperar para que se carge un elemento.| Se debe ejecutar muchas veces una misma prueba debido a que muchas veces termina en otra parte diferente a la ruta especificada. |