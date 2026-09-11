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