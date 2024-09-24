# Programming rules

## reglas para los controladores
* todo controlador debe ser de tipo clase.
* Todo controlador debe heredar de una clase generica proporcionada por django.

## reglas para las vistas
* Todo template debe ser html.
* Cada template debe evitar incluir logica de negocio

## regla para los modelos
* Asegurar que los campos sensibles o confidenciales estén bien protegidos
* Todo modelo debe tener nombre en singular y que comience por mayuscula
* Todo modelo debe tener definido  correctamente la relacion con otros modelos y utilizar on_delete para eliminar datos que se relacionen

## reglas para rutas
* toda ruta debe estar asociada a un View.
* toda ruta debe de tener un nombre claro utilizando el atributo name, que sea suficientemente descriptivo para saber a que controlador esta asociado
* las rutas deben estar guardadas en diferentes urls.py segun la aplicacion y usar include() en proyecto para mantener la organizacion