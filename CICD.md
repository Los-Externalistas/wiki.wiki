# Introducción
# ¿Qué es CI/CD?
La integración y la distribución continuas (CI/CD)
La CI/CD es un método para distribuir las aplicaciones a los clientes con frecuencia mediante el uso de la automatización en las etapas del desarrollo de las aplicaciones. Los principales conceptos que se le atribuyen son la integración, la distribución y la implementación continuas. Se trata de una solución para los problemas que puede generar la integración del código nuevo para los equipos de desarrollo y de operaciones.

Cuando se habla de CI/CD, en realidad se está hablando de varios procesos relacionados: integración continua, entrega continua e implementación continua.

Integración continua. Los cambios de código se combinan con frecuencia en la rama principal. Los procesos automatizados de compilación y pruebas garantizan que el código de la rama principal siempre tenga una calidad de producción.

Entrega continua. Los cambios en el código que pasan el proceso de CI se publican automáticamente en un entorno similar al de producción. La implementación en el entorno de producción real puede requerir aprobación manual, pero, en caso contrario, se realiza automáticamente. El objetivo es que el código siempre esté listo para implementarse en producción.

Implementación continua. Los cambios de código que pasan los dos pasos anteriores se implementan automáticamente en producción.

# ¿Por qué es importante una sólida canalización de CI/CD?

En una aplicación monolítica tradicional, hay una canalización de compilación única cuya salida es el ejecutable de la aplicación. Todo el trabajo de desarrollo se envía a esta canalización. Si se encuentra un error de alta prioridad, debe integrarse, probarse y publicarse una corrección, lo que puede retrasar el lanzamiento de nuevas características. Puede mitigar estos problemas con módulos correctamente factorizados y el uso de ramas de características para minimizar el impacto de los cambios de código. No obstante, a medida que la aplicación se hace más compleja y se van añadiendo más características, el proceso de publicación de un monolito tiende a hacerse más frágil, con lo que tiene más posibilidades de presentar errores.

Según la filosofía de los microservicios, nunca debería haber una larga serie de versiones en la que todos los equipos tengan que hacer cola. El equipo que compila el servicio "A" podrá publicar una actualización en cualquier momento, sin tener que esperar a que los cambios realizados en el servicio "B" se combinen, prueben e implementen.
Para lograr una velocidad de publicación elevada, la canalización de versiones debe estar automatizada y ser muy confiable para minimizar el riesgo. Si hace lanzamientos a producción una o más veces al día, las regresiones o las interrupciones del servicio deben ser poco frecuentes. Al mismo tiempo, si se implementa una actualización con errores, debe disponer de un método fiable para ponerla al día o revertirla rápidamente a una versión anterior de un servicio.

Estos son algunos objetivos de un proceso de CI/CD sólido para una arquitectura de microservicios:

Cada equipo puede compilar e implementar los servicios que posee de forma independiente, sin afectar ni interrumpir a otros equipos.

Antes de implementar en producción una nueva versión de un servicio, se implementa en entornos de desarrollo, pruebas y control de calidad para su validación. Se aplican pruebas de calidad en cada fase.

Se puede implementar una nueva versión de un servicio en paralelo con la versión anterior.

Hay en vigor directivas de control de acceso suficientes.

En el caso de las cargas de trabajo en contenedor, puede confiar en las imágenes de contenedor que se implementan en producción.
