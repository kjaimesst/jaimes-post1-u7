# Productos Web - Spring Boot + Thymeleaf

## Descripción del proyecto
Este proyecto es una aplicación web desarrollada con Spring Boot bajo el patrón de arquitectura MVC. Permite gestionar productos mediante operaciones CRUD como crear, listar, editar y eliminar productos. Los datos se almacenan en memoria usando un HashMap, por lo tanto no utiliza base de datos.

## Tecnologías utilizadas
- Java 17  
- Spring Boot 3.3.x  
- Spring MVC  
- Thymeleaf  
- Maven  

## Funcionalidades
- Listado de productos  
- Creación de productos  
- Edición de productos  
- Eliminación de productos  
- Interfaz web con Thymeleaf  
- Manejo de datos en memoria  

## Ejecución del proyecto
1. Clonar o descargar el repositorio  
2. Abrir el proyecto en un IDE como IntelliJ, Eclipse o VS Code  
3. Ejecutar la clase principal ProductosWebApplication  
4. Ejecutar el proyecto con Maven usando el comando mvn spring-boot:run  
5. Abrir en el navegador http://localhost:8080/productos  

## Estructura del proyecto
src/main/java: controller (controladores del sistema), model (clases de datos), service (lógica de negocio), ProductosWebApplication (clase principal)  
src/main/resources: templates (vistas Thymeleaf), static (css, js e imágenes), application.properties (configuración del proyecto)  

## Notas del proyecto
Los datos se almacenan en memoria usando HashMap, no utiliza base de datos, es un proyecto académico para aprender Spring Boot, MVC y Thymeleaf, los datos se pierden al reiniciar la aplicación  

## Autor
Oriana Jaimes  
Estudiante de ingeniería de sistemas