# Actividad — Administración de Estudiantes con Blazor

Aplicación web desarrollada con **Blazor (.NET 10)** para registrar, listar y eliminar estudiantes. El formulario valida los datos con anotaciones de datos y mantiene la información en memoria durante la sesión del servidor.

## Propósito

Practicar el desarrollo de componentes interactivos en Blazor mediante una actividad de administración de estudiantes:

- Capturar nombre, correo y calificación.
- Validar los datos antes de guardar.
- Mostrar los estudiantes registrados en una tabla.
- Permitir eliminar estudiantes de la lista.
- Mostrar el total de estudiantes registrados.

El documento original de la actividad está en [`actX/Actividad_Estudiantes.pdf`](actX/Actividad_Estudiantes.pdf).

## Funcionamiento

1. La aplicación se inicia en la página de inicio (`/`).
2. En el menú lateral se elige **Estudiantes** o se navega a `/estudiantes`.
3. El usuario llena el formulario **Nuevo estudiante**:
   - **Nombre:** obligatorio.
   - **Correo:** obligatorio y con formato de correo válido.
   - **Calificación:** valor numérico entre 0 y 10.
4. El botón **Guardar** permanece deshabilitado hasta que el formulario sea válido.
5. Al guardar, se agrega una copia del estudiante a una lista en memoria y el formulario se limpia para una nueva captura.
6. La tabla **Lista de estudiantes** muestra nombre, correo y calificación.
7. El botón de eliminar quita al estudiante de la lista.
8. Al final se muestra el total de estudiantes registrados.

> Los datos se almacenan únicamente en memoria. No hay base de datos ni persistencia: al recargar la página o reiniciar la aplicación, la lista se vacía.

## Tecnologías

- **.NET 10** (`net10.0`)
- **Blazor Web App** con renderizado interactivo del lado del servidor (`InteractiveServer`)
- **C#** y componentes Razor (`.razor`)
- **DataAnnotations** para validar el modelo
- **Bootstrap 5** para los estilos
- **ASP.NET Core** como servidor web

## Estructura del proyecto

```text
Actividad-Administracion-Estudiantes-Blazor/
├── .gitignore
└── actX/
    ├── Program.cs                         Configuración de Blazor y del pipeline HTTP
    ├── actX.csproj                        Proyecto web de .NET 10
    ├── appsettings.json                   Configuración general
    ├── appsettings.Development.json       Configuración de desarrollo
    ├── Actividad_Estudiantes.pdf          Documento de la actividad
    ├── Components/
    │   ├── App.razor                      Documento HTML raíz
    │   ├── Routes.razor                   Enrutador de componentes
    │   ├── _Imports.razor                 Importaciones comunes de Razor
    │   ├── Layout/
    │   │   ├── MainLayout.razor           Diseño principal
    │   │   ├── NavMenu.razor              Menú de navegación
    │   │   └── ReconnectModal.razor       Aviso de reconexión de Blazor Server
    │   └── Pages/
    │       ├── Home.razor                 Página de inicio
    │       ├── Estudiantes.razor          Formulario, listado y eliminación
    │       ├── Counter.razor              Página de ejemplo de la plantilla
    │       ├── Weather.razor              Página de ejemplo de la plantilla
    │       ├── Error.razor                Página de error
    │       └── NotFound.razor             Página 404
    ├── Models/
    │   └── Estudiante.cs                  Modelo con las validaciones
    ├── Properties/launchSettings.json     Perfiles de ejecución local
    └── wwwroot/                           Archivos estáticos (Bootstrap, CSS, favicon)
```

## Modelo y validaciones

El modelo `Models/Estudiante.cs` define los datos y las reglas:

| Campo | Regla |
|---|---|
| `Nombre` | Obligatorio |
| `Correo` | Obligatorio y con formato de correo válido |
| `Calificacion` | Entre 0 y 10 |

El componente `Components/Pages/Estudiantes.razor` usa `EditForm`, `DataAnnotationsValidator` y `EditContext` para validar en tiempo real y habilitar el botón **Guardar** solo cuando todo es correcto.

## Cómo ejecutar

Requisitos:

- [.NET 10 SDK](https://dotnet.microsoft.com/download)

Pasos:

```bash
git clone https://github.com/Noroberrt3774/Actividad-Administracion-Estudiantes-Blazor.git
cd Actividad-Administracion-Estudiantes-Blazor/actX
dotnet restore
dotnet run
```

Abre en el navegador la URL que muestra la consola (por ejemplo `http://localhost:5000`) y entra a `/estudiantes`.

## Casos de prueba

| Caso | Entrada | Resultado esperado |
|---|---|---|
| Registro válido | Nombre, correo válido y calificación de 0 a 10 | El estudiante aparece en la tabla |
| Nombre vacío | Nombre vacío | Se muestra el error y no se puede guardar |
| Correo inválido | Texto sin formato de correo | Se muestra el error y no se puede guardar |
| Calificación fuera de rango | Menor que 0 o mayor que 10 | Se muestra el error y no se puede guardar |
| Eliminar | Clic en el botón de eliminar | El estudiante desaparece y el total disminuye |
| Recargar la página | Recargar el navegador | La lista vuelve a estar vacía (datos en memoria) |
