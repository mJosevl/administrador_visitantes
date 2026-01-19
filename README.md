# administrador_visitantes
🚀 Aventurándome en el mundo de Android

> App Android para gestionar y registrar visitas en edificios/condominios de forma eficiente y segura.

## Tabla de contenidos
- [Resumen](#resumen)
- [Características](#características)
- [Stack técnico](#stack-técnico)
- [Modelo de datos](#modelo-de-datos)
- [Arquitectura](#arquitectura)
- [Cómo ejecutar](#cómo-ejecutar)
- [Estructura del proyecto](#estructura-del-proyecto)
- [Futuras mejoras](#futuras-mejoras)
- [Referencias](#referencias)

## Resumen
Este proyecto, llamado nombre_apellido_20240506, es una aplicación móvil desarrollada en Kotlin para la empresa Mi Administración. Su propósito es gestionar el control y registro de visitas en edificios y condominios, facilitando el registro de entradas y salidas de visitantes de manera eficiente y segura.

Requerimientos
La aplicación cumple con los siguientes requerimientos:

Registro persistente de visitantes incluyendo RUT, nombre, apellido, hora de entrada, departamento o casa de visita, y hora de salida.
Confirmación de registro mediante un mensaje de éxito.
Modificación de la fecha y hora de salida.
Listado de todas las visitas registradas.
Capacidad para compartir datos de visitantes con otras aplicaciones.
## Características
- Registro persistente de visitantes con RUT, nombre, apellido y horarios.
- Confirmación de registro con mensaje de éxito.
- Edición de la hora de salida.
- Listado de todas las visitas registradas.
- Compartir datos de visitas con otras aplicaciones vía Content Provider.

## Stack técnico
- Kotlin
- Android SDK
- SQLite
- Content Provider

## Modelo de datos
Se utiliza SQLite para la persistencia de datos debido a su integración nativa con Android y su capacidad para manejar datos estructurados de manera eficiente. Se ha definido una base de datos llamada VisitorDatabase.db con una tabla visitors que incluye las siguientes columnas:

rut: RUT del visitante (clave primaria).
firstName: Nombre del visitante.
lastName: Apellido del visitante.
entryTime: Hora de entrada.
exitTime: Hora de salida.
apartment: Departamento o casa visitada.
## Arquitectura
### Content Provider
El PersonaProvider permite compartir información de visitantes con otras aplicaciones a través de un ContentProvider, asegurando que la interacción con los datos sea segura y controlada. Esto se logra mediante URI específicas que permiten la consulta e inserción de datos.

### Clases principales
DatabaseHelper: Gestiona la creación y actualización de la base de datos.
Visitor: Modelo de datos para los visitantes.
MainActivity: Interfaz principal que muestra el listado de visitantes y permite la navegación a las funcionalidades de registro y edición.
AddVisitorActivity: Permite el registro de nuevos visitantes y la edición de la hora de salida.
VisitorsAdapter: Adaptador para la visualización de visitantes en un RecyclerView.
### Funcionalidad de compartir datos
El proveedor de contenidos implementado permite a otras aplicaciones acceder a los datos de visitantes bajo estrictos controles de seguridad, utilizando URIs específicas y métodos adecuados para cada tipo de operación (consulta, inserción, actualización y eliminación).

## Cómo ejecutar
1. Abre el proyecto con Android Studio.
2. Sincroniza Gradle.
3. Ejecuta la app en un emulador o dispositivo físico.

## Estructura del proyecto
```
app/
  src/
    main/
      java/...        # Activities, adapters y modelos
      res/...         # Layouts, strings, etc.
```

## Futuras mejoras
- Integración con sistemas de seguridad física.
- Notificaciones en tiempo real de entradas/salidas.
- UI más interactiva con mejores estados vacíos y feedback.

Referencias
Documentación oficial de Android para SQLite y Content Providers.
Android Developers
Ejemplos y tutoriales específicos de Kotlin y manejo de bases de datos en Android.
