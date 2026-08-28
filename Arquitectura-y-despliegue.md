### Arquitectura Adoptada

Para el desarrollo de este sistema se ha adoptado una arquitectura de monolito en capas basado en ABP Framework (Layered Application).

-Esta estructura permite organizar el software de manera limpia y mantenible dentro de un entorno unificado, sin la complejidad operativa que conllevan otros paradigmas distribuidos. 

## Características Principales

* Despliegue y gestión unificada: El sistema se compone de un único backend desplegable, centralizado en un único repositorio de código fuente y gestionado mediante un único pipeline de integración y despliegue continuos. 

* Ausencia de microservicios: No se emplean microservicios ni módulos que se desplieguen de forma independiente. Todo el backend opera como una unidad cohesiva.  

* Separación lógica por capas: El código mantiene una estricta división lógica de responsabilidades dividida en cuatro pilares fundamentales: 

  * Presentación, Aplicación, Dominio e Infraestructura.  

## Responsabilidades de los Componentes
* Cada parte del sistema cumple un rol específico dentro de la arquitectura en capas:

  * Angular: Implementa la interfaz de usuario del lado del cliente, permitiendo la interacción fluida y dinámica con los usuarios.
 
  * HttpApi/Host: Funciona como el punto de entrada al servidor, exponiendo la API web que comunica el frontend con el núcleo de la aplicación.
  
  * Application: Capa encargada de coordinar los casos de uso del sistema, actuando como un puente entre la interfaz de usuario y la lógica de negocio.

  * Domain: Representa el corazón del negocio; contiene el modelo conceptual puro junto con sus reglas y políticas de dominio. 

  * EntityFrameworkCore: Resuelve la persistencia de los datos, gestionando el mapeo objeto-relacional y la comunicación con la base de datos. 

## Análisis de Ventajas y Riesgos
Ventaja principal:

* La menor complejidad general para diseñar, desarrollar, probar y desplegar la aplicación a lo largo de la cursada, permitiendo que el equipo focalice sus esfuerzos en resolver el dominio del problema antes que en la infraestructura.  

Riesgo principal: 

* El acoplamiento interno de código. Si no se respetan de manera estricta los límites y responsabilidades de cada capa, las reglas de negocio pueden terminar mezcladas con la infraestructura o la interfaz, perdiendo las ventajas del diseño modular.  

## Operaciones principales del sistema

* Buscar un producto: Consultar el catálogo externo (Open Food Facts) por código de barras o texto para conocer su información nutricional y detalles.
* Gestionar perfil y preferencias: Configurar los datos personales del usuario y administrar la lista de alérgenos o ingredientes a vigilar.  
* Guardar producto y administrar despensa: Registrar un producto en la base de datos interna y agregarlo a la despensa personal indicando cantidad, unidad y fecha de vencimiento.  
* Generar advertencias informativas: Contrastar automáticamente los alérgenos e ingredientes del producto con las preferencias configuradas por el usuario al consultar, guardar o agregar un ítem.  
* Controlar vencimientos y consumo: Listar los ítems de la despensa próximos a vencer, actualizar cantidades, registrar notas privadas o marcar productos como consumidos.  

## [Diagrama UML de clases conceptual](https://mermaid.ai/d/b680eaac-31d0-438f-b26f-672d80a9a037)

<img width="1364" height="864" alt="image" src="https://github.com/user-attachments/assets/851094df-cc27-4700-8384-7c130d4d085e" />

## Invariantes del dominio
* Propiedad exclusiva de la despensa: Cada ítem de despensa pertenece a un único usuario, y ningún usuario estándar puede leer, modificar o eliminar ítems, alertas o notas que pertenezcan a la despensa de otro usuario.
* Unicidad de productos internos: Un producto interno se identifica de manera única por su código de barras externo cuando dicho código existe, evitando duplicados para un mismo producto en la base de datos.
* Validación condicional de alérgenos: Una advertencia o incompatibilidad solo puede generarse a partir de información disponible en el producto; si faltan datos esenciales como ingredientes o alérgenos, el resultado debe indicarse explícitamente como no verificable.
* Validez de cantidades y fechas: La cantidad de un ítem dentro de la despensa no puede ser un valor negativo o igual a cero, y toda fecha de vencimiento asignada debe corresponder a un formato temporal válido.
* Trazabilidad de la integración externa: Las búsquedas externas realizadas en Open Food Facts deben registrarse métricamente para control de uso, pero el sistema tiene prohibido persistir datos sensibles de autenticación o el contenido completo de la respuesta como un log.
* Asociación de notas privadas: Toda nota personal o anotación guardada debe estar estrictamente vinculada a un ítem específico dentro de la despensa del usuario.
 
## [Diagrama de componentes](https://mermaid.ai/app/projects/cd131e3e-3251-4552-aac6-0da2374e50b0/diagrams/56564f58-5a93-43bc-bad0-57ca3a1b48b9/version/v0.1/edit?fromOnboarding=true)

<img width="397" height="419" alt="image" src="https://github.com/user-attachments/assets/0035af44-e553-489a-a259-7ddfb547d9fa" />

## [Diagrama UML de despliegue](https://mermaid.ai/app/projects/cd131e3e-3251-4552-aac6-0da2374e50b0/diagrams/90fa2fe9-e880-4557-af7d-1508beb0e8a1/version/v0.1/edit?entryPoint=Share+invitation)

<img width="738" height="647" alt="image" src="https://github.com/user-attachments/assets/61fdaeb4-bdf0-46a3-80c1-6498588b6ef6" />