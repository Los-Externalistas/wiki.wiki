# ¿Qué es un POD?

En Kubernetes, un **Pod** es la unidad más pequeña y básica en el modelo de implementación. Representa un entorno de ejecución para un conjunto de uno o más contenedores relacionados que comparten el mismo espacio de red y recursos, y que son gestionados de manera conjunta por Kubernetes. Es importante destacar que los contenedores dentro de un Pod comparten el mismo contexto y comparten la misma dirección IP y puerto del host.

Algunas características clave de los Pods en Kubernetes:

1. **Co-localización:** Los contenedores dentro de un Pod comparten el mismo espacio de red y recursos, permitiendo la comunicación directa y el uso compartido de almacenamiento.
2. **Atomicidad:** Los contenedores dentro de un Pod se despliegan y escalan de manera conjunta, lo que significa que son tratados como una unidad única durante las operaciones de implementación y escala.
3. **Compartición de recursos:** Los Pods pueden compartir volúmenes de almacenamiento y otros recursos, facilitando la colaboración entre los contenedores.
4. **Aislamiento de red:** Aunque los contenedores dentro de un Pod comparten una dirección IP y puertos, están aislados del resto del clúster. Esto significa que los Pods pueden comunicarse entre sí de manera eficiente, pero están aislados de otros Pods.

Los Pods son la abstracción más básica y fundamental en Kubernetes, y son esenciales para la implementación y operación de aplicaciones contenerizadas. Un Pod puede contener un solo contenedor o varios contenedores que trabajan juntos como una aplicación coherente. La elección de utilizar múltiples contenedores en un Pod depende de la naturaleza de la aplicación y la necesidad de compartir recursos y contextos.

## Algunos comandos de PODs
```bash
kubectl run nginx --image nginx # Kubernetes descarga la imagen de nuestro servicio desde el repositorio de 
# Docker Hub y la ejecuta cuando esta descargada

kubectl get pods # Obtiene una lista de los PODs creados

kubectl describe pod nginx # Muestra una descripcion mas detallada sobre el pod especificado

kubectl get pods -o wide # Muestra algo mas de informacion de los pods listados
```

# ¿Qué es un fichero YAML?

Un archivo YAML (YAML Ain't Markup Language o YAML es un lenguaje de marcado recursivo) es un formato de serialización de datos que es legible por humanos y fácil de escribir. YAML se utiliza comúnmente para configurar y describir la estructura de datos de una manera que sea fácil de entender tanto para humanos como para máquinas.

En el contexto de Kubernetes y otros sistemas de orquestación de contenedores, los archivos YAML son muy utilizados para definir la configuración y los recursos del clúster. Los archivos YAML en Kubernetes se utilizan para describir objetos como pods, servicios, despliegues y otros recursos.

Un fichero YAML puede describir los siguientes valores:

### Key Value Pair

```yaml
Fruit: Apple
Vegetable: Carrot
Liquid: Water
Meat: Chicker
```

En este ejemplo se define unas claves y sus valores por separado. Las claves aparecen en rojo y sus valores en blanco

### Array/List

```yaml
Fruits:
- Orange
- Apple
- Banana

Vegetables:
- Carrot
- Fruit
- Tomato
```

En este ejemplo se define una lista de valores (array). Enumeramos frutas y verduras y establecemos ciertos valores precedidos de una raya. Esta raya indica que es un elemento del array.

### Dictionary / Map

```yaml
Banana: 
	Calories: 105
	Fat: 0.4 g
	Carbs: 27 g

Grapes:
	Calories: 62
	Fat: 0.3 g
	Carbs: 16 g
```

En este ejemplo definimos un diccionario de datos, un diccionario es un conjunto de propiedades agrupadas bajo un elemento. Se debe tener en cuenta los espacios y tabulaciones que se realizan en este ejemplo.

Los espacios son importantes, en el código anterior las propiedades del plátano están las 3 agrupadas de manera que indica que son 3 propiedades del plátano. Si se metiera un espacio,  por ejemplo, en grasas y carbohidratos, estos pasarían a ser propiedades de las calorías, y eso no tiene mucho sentido y daría un error.