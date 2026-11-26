Archivos iniciales para preparar el despliegue de MotelArcoiris en Render.

Contenido:
- Dockerfile: imagen PHP 7.1 + Apache y dependencias PHP requeridas.
- .dockerignore: excluye credenciales y dependencias locales del contexto Docker.
- docker/apache-laravel.conf: permite que Apache sirva Laravel desde /public.

IMPORTANTE:
1. No desplegar todavía. Falta definir y probar la base de datos y las variables de entorno.
2. El proyecto contiene seeders con datos personales y contraseñas de prueba conocidas. No ejecutar esos seeders en un servicio público hasta sanitizarlos/cambiarlos.
3. PHP 7.1 está fuera de soporte. Esta configuración es solo para una instancia temporal de revisión del proyecto antiguo, no para producción.
4. Estos archivos no han sido probados mediante un build en Render.
