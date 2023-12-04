# Introducción
# ¿Qué es CI/CD?
La integración y la distribución continuas (CI/CD)
La CI/CD es un método para distribuir las aplicaciones a los clientes con frecuencia mediante el uso de la automatización en las etapas del desarrollo de las aplicaciones. Los principales conceptos que se le atribuyen son la integración, la distribución y la implementación continuas. Se trata de una solución para los problemas que puede generar la integración del código nuevo para los equipos de desarrollo y de operaciones.

Cuando se habla de CI/CD, en realidad se está hablando de varios procesos relacionados: integración continua, entrega continua e implementación continua.

Integración continua. Los cambios de código se combinan con frecuencia en la rama principal. Los procesos automatizados de compilación y pruebas garantizan que el código de la rama principal siempre tenga una calidad de producción.

Entrega continua. Los cambios en el código que pasan el proceso de CI se publican automáticamente en un entorno similar al de producción. La implementación en el entorno de producción real puede requerir aprobación manual, pero, en caso contrario, se realiza automáticamente. El objetivo es que el código siempre esté listo para implementarse en producción.

Implementación continua. Los cambios de código que pasan los dos pasos anteriores se implementan automáticamente en producción.

# Ventajas
El objetivo del diseño de las aplicaciones modernas es que los desarrolladores puedan trabajar de forma simultánea en distintas funciones de la misma aplicación. Sin embargo, si una empresa fusiona todo el código fuente diversificado en un solo día (conocido como el "día de la fusión"), las tareas pueden tornarse tediosas, manuales y muy lentas. Esto se debe a que si un desarrollador que trabaja de forma aislada implementa un cambio en una aplicación, existe la posibilidad de que entre en conflicto con las modificaciones que otros desarrolladores implementaron al mismo tiempo. El problema puede agravarse aún más si cada desarrollador personaliza su propio entorno de desarrollo integrado local, en lugar de que todo el equipo adopte un IDE basado en la nube.

La integración continua (CI) permite que los desarrolladores fusionen los cambios del código en un repositorio compartido con mayor frecuencia, o incluso a diario. Una vez que se incorporan las modificaciones del desarrollador, se validan con la compilación automática de la aplicación y la ejecución de distintas pruebas automatizadas (generalmente, de unidad e integración), para garantizar que los cambios no hayan introducido una falla. Esto significa que se debe probar todo, desde las clases y el funcionamiento hasta los distintos módulos que conforman toda la aplicación. Si una prueba automática detecta un conflicto entre el código nuevo y el actual, la CI facilita la resolución de esos errores con rapidez.

# Desventajas 

Se deben aprender nuevos conjuntos de habilidades
Curva de aprendizaje empinada para implementar la automatización
Gran inversión inicial
Los sistemas heredados rara vez admiten CI / CD
Alto grado de disciplina y dedicación a la calidad.

# Arquitectura
# ¿Por qué es importante una sólida canalización de CI/CD? 
En una aplicación monolítica tradicional, hay una canalización de compilación única cuya salida es el ejecutable de la aplicación. Todo el trabajo de desarrollo se envía a esta canalización. Si se encuentra un error de alta prioridad, debe integrarse, probarse y publicarse una corrección, lo que puede retrasar el lanzamiento de nuevas características. Puede mitigar estos problemas con módulos correctamente factorizados y el uso de ramas de características para minimizar el impacto de los cambios de código. No obstante, a medida que la aplicación se hace más compleja y se van añadiendo más características, el proceso de publicación de un monolito tiende a hacerse más frágil, con lo que tiene más posibilidades de presentar errores.

Según la filosofía de los microservicios, nunca debería haber una larga serie de versiones en la que todos los equipos tengan que hacer cola. El equipo que compila el servicio "A" podrá publicar una actualización en cualquier momento, sin tener que esperar a que los cambios realizados en el servicio "B" se combinen, prueben e implementen.
Para lograr una velocidad de publicación elevada, la canalización de versiones debe estar automatizada y ser muy confiable para minimizar el riesgo. Si hace lanzamientos a producción una o más veces al día, las regresiones o las interrupciones del servicio deben ser poco frecuentes. Al mismo tiempo, si se implementa una actualización con errores, debe disponer de un método fiable para ponerla al día o revertirla rápidamente a una versión anterior de un servicio.
# Un repositorio frente a varios repositorios
Antes de crear un flujo de trabajo de CI/CD, es preciso saber cómo se va a estructurar y administrar el código base.

¿Los equipos trabajan en repositorios independientes o en un único repositorio?
¿Cuál es su estrategia de ramificación?
¿Quién puede insertar código en producción? ¿Hay un rol de administrador de versión?
El enfoque del repositorio único cada vez tiene más adeptos, pero ambos métodos tienen sus ventajas y desventajas.
###  **Ventajas;**
* **Un repositorio:** Uso compartido de código
Mayor facilidad para estandarizar el código y las herramientas
Mayor facilidad para refactorizar el código
Detectabilidad (vista única del código)
* **Varios repositorios:** Propiedad clara por equipo
Posiblemente menos conflictos en la fusión mediante combinación
Ayuda a aplicar el desacoplamiento de los microservicios
### Desafíos;
* **Un repositorio:** Los cambios en el código compartido pueden afectar a varios microservicios
Mayor posibilidad de conflictos en la fusión mediante combinación
Las herramientas se deben escalar a un código base grande
Control de acceso
Proceso de implementación más complejo
* **Varios repositorios:** Mayor dificultad para compartir código
Mayor dificultad para aplicar los estándares de codificación
Administración de dependencias
Código base difuso, mala detectabilidad
Falta de infraestructura compartida


