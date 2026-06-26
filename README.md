# Rendering y Visualizacion Realista

Proyecto base de practicas para la asignatura de Rendering y Visualizacion Realista, construido sobre la plantilla `APIS_2024-VK-RTSDL`.

Este repositorio recoge el trabajo sobre el trazador de rayos de la asignatura, con especial foco en la implementacion de:

- ray casting basico
- iluminacion local
- sombras
- reflexion
- refraccion
- iluminacion global mediante photon mapping

## Vision General

El motor ya proporciona la mayor parte de la infraestructura:

- carga de escenas y materiales
- transformaciones de camara y objetos
- deteccion de colisiones rayo-triangulo
- acceso al color del material o textura en el punto de impacto
- render por SDL para el modo Ray Tracing

El trabajo principal del alumno se concentra en el archivo:

- [RayTracerImplementar.cpp](./RayTracerImplementar.cpp)

Ese archivo es el corazon de las practicas. Ahi se implementan las decisiones de iluminacion, rebotes, sombras y propagacion de fotones.

## Que Hace Cada Parte

### 1. Color base del punto de colision

La funcion `computeColorLight(...)` recibe el punto donde un rayo ha impactado contra una superficie.

En esa colision, el motor ya ha calculado:

- posicion del punto
- normal
- coordenadas de textura
- color final del punto

Por eso el color base del objeto se obtiene de forma directa con:

```cpp
finalColor = coll.point.color;
```

Ese color puede venir:

- de una textura
- del color plano del material

### 2. Iluminacion local

La funcion `computeLambertLight(...)` calcula la contribucion de la luz sobre el punto de impacto usando el modelo pedido en clase:

- componente ambiente
- componente difusa
- componente especular

Conceptualmente:

- `ambient`: asegura una iluminacion minima
- `diffuse`: depende del angulo entre la normal y la luz
- `specular`: depende del angulo entre el visor y la direccion reflejada

### 3. Mezcla entre color y luz

Una vez calculada la luz, se aplica al color base del objeto:

```cpp
finalColor *= computeLambertLight(...);
```

Esto es importante porque:

- el objeto aporta su color propio
- la luz decide cuanto de ese color se ve

### 4. Sombras

La practica usa el metodo `isVisible(...)` para comprobar si un punto puede "ver" a la luz.

Si hay un objeto entre el punto y la fuente:

- el punto queda en sombra

Si no hay obstaculos:

- el punto se ilumina

### 5. Reflexion y refraccion

En las practicas avanzadas se lanzan nuevos rayos a partir del punto de colision:

- reflejados si el material es reflectante
- refractados si el material es transparente

Eso convierte el trazador en un sistema recursivo con rebotes controlados por `bounces`.

### 6. Photon Mapping

Para iluminacion global, el motor permite emitir fotones desde las luces y almacenarlos en mapas espaciales:

- `photonMap`
- `causticMap`

Luego, al sombrear un punto, se buscan los fotones cercanos para estimar la radiancia indirecta.

## Archivos Importantes

### Codigo principal del alumno

- [RayTracerImplementar.cpp](./RayTracerImplementar.cpp): implementacion de color, iluminacion, sombras, reflexion, refraccion y fotones

### Configuracion de escenas

- [APIS3D_2024.cpp](./APIS3D_2024.cpp): punto de entrada del programa
- [demos.cpp](./demos.cpp): escenas de prueba y configuracion del render
- [demos.h](./demos.h): declaraciones de demos

### Motor y utilidades

- [mapi/SDLRayTraceRender.h](./mapi/SDLRayTraceRender.h): interfaz del render por ray tracing
- [mapi/SDLRayTraceRender.cpp](./mapi/SDLRayTraceRender.cpp): pipeline del render, trazado base y visibilidad
- [mapi/AABB.cpp](./mapi/AABB.cpp): colisiones y recuperacion del color y normal del punto
- [mapi/Material.h](./mapi/Material.h): propiedades del material
- [mapi/Light.h](./mapi/Light.h): definicion de luces

### Datos de escena

- [data/](./data): materiales, mallas, shaders y escenas de prueba

## Estado Actual del Proyecto

El repositorio queda preparado para depurar la iluminacion local sobre Suzanne en una escena simplificada:

- solo el mono en pantalla
- reflexion desactivada
- refraccion desactivada
- material ajustado para recibir luz durante la fase de pruebas

Esto permite validar la practica 1 de forma aislada antes de continuar con sombras, reflexion y refraccion.

## Como Ejecutarlo

### Visual Studio

1. Abrir `M_API3D.sln`
2. Seleccionar la configuracion deseada
3. Ejecutar el proyecto principal

### Punto de entrada

La demo activa se selecciona en:

- [APIS3D_2024.cpp](./APIS3D_2024.cpp)

Actualmente se usa `skybox1RT()` como escena de pruebas de ray tracing.

## Estructura Recomendada de Trabajo

Orden recomendado para implementar y validar:

1. color base
2. iluminacion local
3. sombras
4. reflexion
5. refraccion
6. iluminacion global

Este orden reduce errores y facilita comprobar cada avance visualmente.

## Notas

- El proyecto incluye librerias externas necesarias para compilar en la plantilla original.
- Los directorios de build y archivos temporales deben quedar fuera del control de versiones.
- El comportamiento de algunos materiales, como Suzanne de cristal, puede cambiar segun la fase de la practica para facilitar pruebas aisladas.

## Autor

Trabajo academico para la asignatura de Rendering y Visualizacion Realista.
