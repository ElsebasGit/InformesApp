# Proyecto de Informes RDLC - Catálogo de Productos

Este proyecto implementa un sistema de gestión de informes utilizando tecnología RDLC en una aplicación Windows Forms (.NET 9).

## Características Implementadas

1.  **Conexión a Datos y DataSet**: 
    - Se utiliza el motor **SQL Server Expres LocalDB** (`(localdb)\mssqllocaldb` - Base de datos: `ProductosReportDB`).
    - El reporte carga los datos dinámicamente usando un *Object Data Source* directo desde el código de la aplicación.
    - El DataSet en el informe coincide con los campos requeridos y extraídos de la base de datos: `Nombre`, `Precio`, `Categoria`, `Stock`.
    
2.  **Informe Básico**:
    - Visualización de la lista completa de productos.
    - Encabezados profesionales con fondo azul acero y texto en blanco.
    - Formateo del campo `Precio` como moneda (Currency).

3.  **Informe con Agrupación y Subtotales**:
    - Los productos se agrupan automáticamente por **Categoría**.
    - Se muestra una fila de subtotal para cada grupo que suma los precios de los productos de esa categoría.

4.  **Informe con Filtro (Parámetro)**:
    - Se ha añadido un parámetro de informe `ParamCategoria`.
    - La interfaz de usuario permite seleccionar una categoría específica desde un ComboBox.
    - El informe muestra dinámicamente solo los productos de la categoría seleccionada y actualiza el encabezado del filtro en el reporte.

5.  **Exportación**:
    - El formulario (además del propio visor nativo) incluye botones para exportación manual a **PDF** y **CSV**.

## Instrucciones para Ejecutar

1.  Asegúrate de tener el SDK de .NET 9 y **SQL Server Express LocalDB** instalado.
2.  Navega a la carpeta root del proyecto `ProductosReportApp` con tu terminal.
3.  Ejecuta el comando:
    ```bash
    dotnet run
    ```
4.  Carga inicial: Al ejecutar por primera vez, la clase `DatabaseInitializer` se conectará automáticamente a LocalDB y creará la base de datos `ProductosReportDB` con datos de prueba si no existe.
5.  Uso: Usa el desplegable de la parte superior para filtrar por categoría y presiona "Generar Informe".

## Tecnologías Utilizadas
- **Lenguaje**: C#
- **Framework**: .NET 9 (WinForms)
- **Reportes**: RDLC (Microsoft Report Viewer)
- **Base de Datos**: SQL Server LocalDB (`Microsoft.Data.SqlClient`)
- **Librería de Reportes WinForms**: ReportViewerCore.WinForms
