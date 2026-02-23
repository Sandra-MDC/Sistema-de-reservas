# Sistema de Reservas

Aplicación de reservas desarrollada como proyecto práctico utilizando
ASP.NET Core, .NET MAUI y React.\
Permite gestionar recursos reservables, crear y cancelar reservas y
recibir actualizaciones en tiempo real.

------------------------------------------------------------------------

## Tecnologías utilizadas

### Backend

-   **ASP.NET Core Web API**
-   **Entity Framework Core**
-   **JWT** para autenticación
-   **SignalR** para comunicación en tiempo real
-   Base de datos: SQLite / PostgreSQL / MySQL

### App móvil

-   **.NET MAUI**
-   Patrón **MVVM**
-   Consumo de API REST
-   Cliente SignalR

### Web administrativa

-   **React**
-   **TypeScript**
-   Cliente SignalR
-   Gestión de estado para autenticación y reservas

------------------------------------------------------------------------

## Funcionalidades principales

-   Login con JWT
-   Roles: User y Admin
-   CRUD de recursos (Admin)
-   Crear y cancelar reservas
-   Listado de reservas
-   Validación para evitar solapamientos
-   Notificaciones en tiempo real

------------------------------------------------------------------------

## Estructura de carpetas

### Backend

    reservas-backend/
     ├── src/
     │    ├── Reservas.Api
     │    ├── Reservas.Application
     │    ├── Reservas.Domain
     │    └── Reservas.Infrastructure
     └── tests/

### App móvil

    reservas-mobile/
     └── src/
          └── Reservas.Mobile/
               ├── Pages
               ├── ViewModels
               ├── Services
               └── Models

### Web admin

    reservas-web-admin/
     └── src/
          ├── components/
          ├── services/
          ├── state/
          └── realtime/

------------------------------------------------------------------------

## Ejecución básica

### Backend

``` bash
dotnet restore
dotnet ef database update
dotnet run
```

### Web

``` bash
npm install
npm run dev
```

La app móvil se ejecuta desde Visual Studio.

------------------------------------------------------------------------

Proyecto académico orientado a simular un entorno real de desarrollo con
separación por repositorios y trabajo en equipo.
