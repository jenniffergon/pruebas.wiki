
## Ripper
 
| Pros | Contras | 
|--------|---------|
| Se obtuvo mayor cobertura de pruebas.| * El tiempo de ejecución fue bastante lenta.  |
| Es bastante fácil de parametrizar los aspectos que se quieren probar como los browsers, los valores de entrada y los niveles. | La curva de aprendizaje para entender un ripper puede ser compleja. |
| Genera un reporte visual detallado indicando con imágenes las evidencias y los errores de código. | Toma más tiempo debido a que se debe tener un conocimiento previo de la aplicación a probar. |  
| El reporte se puede desplegar en un servidor local para tener mejor visualización. | Fue complejo encontrar una versión compatible entre el Ripper y la aplicación que se probo.|  

## Cypress-Monkey 

| Pros | Contras | 
|--------|---------|
| El tiempo de ejecucion de las pruebas fue mas corto tardando entre 28 a 40 seg. | Es más difícil tener una configuración adecuada y saber cómo ajustar los parámetros de generación de pruebas para tener pruebas mas especificas. | 
| Las pruebas aleatorias permiten ver escenarios donde pueden no pueden haber salida para el usuario.| No se pueden detectar problemas específicos, como por ejemplo si un boton realmente esta realizando la accion que debe ejecutar. |
| Genera un reporte visual y escrito de los errores valdiados. | Al ser pruebas Aleatorias puede existir el caso donde se cierre la sesion o se salga de la pagina que debe analizar.|
| Las pruebas aleatorias permiten tener una cobertura mas amplia en la navegacion de la pagina.| Los resultados pueden ser menos precisos lo que genera "falsos positivos."|
