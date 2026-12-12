# Laravel Backend Case

![PHP](https://img.shields.io/badge/PHP-%5E7.3%20%7C%20%5E8.0-777BB4?style=flat&logo=php&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-%5E8.54-FF2D20?style=flat&logo=laravel&logoColor=white)
![Sanctum](https://img.shields.io/badge/Auth-Laravel%20Sanctum-FF2D20?style=flat&logo=laravel&logoColor=white)

[English](README.md) | Español

> **Nota:** Este proyecto fue desarrollado como un reto técnico para una postulación laboral.

Aplicación backend y API REST en Laravel 8 para la gestión de empleados, con importación de datos desde CSV, control de acceso basado en roles con Laravel Sanctum y vistas Blade para listar y administrar los registros de empleados.

# Requisitos principales

1. Crear una migración de base de datos para importar el archivo `employee_data.csv` proporcionado
2. Crear un seeder de base de datos que lea y procese el archivo CSV para poblar la base de datos
3. Definir un sistema de gestión de usuarios con roles: estándar y administradores
4. Crear una página que muestre todos los datos de los empleados
5. Crear una página que liste los empleados en una tabla
6. Crear una vista autorizada (o conjunto de vistas) solo para administradores para realizar operaciones CRUD y manipular los datos de los empleados en la base de datos
7. Crear un sistema de menú para ayudar a los usuarios a navegar por la aplicación

# Requisitos

- [docker](https://www.docker.com/products/docker-desktop)
- [git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)

# Instalación

1. Clonar el repositorio
```
git clone https://github.com/gmllasacas/laravel_backend_case.git
```

2. Generar los archivos de `vendor`
```
docker run --rm \
    -u "$(id -u):$(id -g)" \
    -v $(pwd):/opt \
    -w /opt \
    laravelsail/php80-composer:latest \
    composer install --ignore-platform-reqs

```

3. Configurar el entorno

Cambiar al directorio raíz del proyecto clonado y luego ejecutar el comando:
```
./vendor/bin/sail up
```
Para comandos futuros, agregar el alias de bash con:
```
alias sail='[ -f sail ] && bash sail || bash vendor/bin/sail'
```

4. Ejecutar las pruebas de funcionalidades (feature tests)
```
sail artisan test
```

5. Ejecutar la migración e importar los datos desde el CSV

El CSV está ubicado en `database/data/employee_data.csv`; otorgar permisos de lectura al archivo si es necesario y luego ejecutar el comando de migración:
```
sail artisan migrate:fresh --seed
```

6. Pruebas de API

Importar la colección y el entorno de Postman para las pruebas de la API:

- La colección: `documents/postman/backend_case.postman_collection.json`
- El entorno: `documents/postman/backend_case-local.postman_environment.json`

Definir la variable `url-api-v1` correcta para el entorno y seleccionar el entorno en Postman.

7. Pruebas de la aplicación

Ir a `http://localhost/` e iniciar sesión con las credenciales de administrador:

- email: `admin@email.com`
- password: `base_app`

8. Completado

- El seeder de empleados procesa y valida el archivo CSV
- Se utiliza Laravel Sanctum para la autenticación
- Hay 2 roles con habilidades (abilities) definidas
- Una página que muestra todos los datos de los empleados: `http://localhost/employees`
- Una página que lista los empleados con acciones CRUD: `http://localhost/employees/filtered`
- Un menú básico para la navegación

9. Pendiente (TODO)
- Agregar validaciones de frontend a los formularios
- El rol estándar está definido; puede ver todas las vistas pero no puede ejecutar todas las acciones
- Agregar políticas (policies) y restricciones a las vistas Blade de la aplicación básica
- La API es funcional, pero también puede beneficiarse de políticas (policies)
