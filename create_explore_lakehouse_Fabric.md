# Laboratorio: Creación y exploracion de un Lakehouse en Microsoft Fabric

## I. Entorno

### 1. Creación del workspace
Accedí a Microsoft Fabric mediante el navegador, inicié sesión con mis credenciales y en la barra lateral izquierda seleccioné el icono de **Workspaces**. Allí creé un nuevo workspace con el nombre **`create_lakehouse`**, asegurándome de seleccionar un modo de licencia que incluyera capacidad de Fabric (en mi caso, elegí la opción de prueba). Una vez creado, el workspace apareció vacío, listo para comenzar.

> ![Pantalla de bienvenida y creación de workspace](img_case/1%20Create%20Workspace.png)  
> ![Asignación de nombre al workspace](img_case/2%20datalake%20name.png)  
> ![Workspace recién creado y vacío](img_case/3%20Empty%20worksapece.png)

### 2. Creación del lakehouse
Desde el workspace, seleccioné la opción **Create** en la barra lateral (si no estaba visible, la fijé mediante el botón de puntos suspensivos). Dentro de la sección **Data Engineering**, elegí **Lakehouse** y le asigné el nombre **`new_lakehouse`**. Tras unos segundos, el lakehouse se abrió mostrando su estructura, con las carpetas **Tables** y **Files** en el explorador.

> ![Selección de Lakehouse en el menú de creación](img_case/4%20Create%20Lakehouse.png)  
> ![Asignación de nombre al lakehouse](img_case/5%20lakehouse%20name.png)  
> ![Entorno del lakehouse recién creado](img_case/6%20entorno%20Lakehouse.png)

## II. Subida de Files

### 3. Subida del archivo CSV al lakehouse
Descargué el archivo `sales.csv` desde la URL proporcionada y lo guardé en mi equipo local. En el lakehouse, dentro de la carpeta **Files**, creé una subcarpeta llamada **data** mediante el menú contextual. Luego, usando la opción **Upload**, seleccioné el archivo `sales.csv` y lo subí a esa carpeta. Una vez completada la carga, verifiqué que el archivo aparecía en la ubicación correcta.

> ![Vista previa de los datos CSV](img_case/7.%20upload%20CSV%20to%20the%20lakehouse.png)  
> ![Opciones para subir archivos](img_case/8%20Proceed%20to%20upload%20file.png)  
> ![Confirmación de subida](img_case/8%20Proceed%20to%20upload%20file%20II.png)  
> ![Archivo cargado en el lakehouse](img_case/9%20file%20uploaded.png)

## III. Exploracion de Atajos

Un shortcut (accesos directo) en Microsoft Fabric OneLake permite conectar datos externos (en Azure Data Lake Storage, Amazon S3, OneLake de otro workspace, etc.) sin necesidad de copiarlos ni moverlos.

Beneficios principales:
1. Sin duplicidad: Evita almacenar los mismos datos dos veces, ahorrando espacio y costos.

2. Cero sobrecarga (No overhead): Elimina la necesidad de crear canalizaciones (pipelines) para copiar datos periódicamente.

3. Consistencia de datos: Al no haber copias, siempre consultas la fuente original y actualizada, evitando problemas de desincronización.

4. Acceso unificado: Facilita ver y analizar datos dispersos desde un único lugar (el Lakehouse).

### 4. Exploración de accesos directos (shortcuts)
Desde el menú de la carpeta **Files**, seleccioné la opción **New shortcut** para explorar los orígenes de datos externos compatibles. Visualicé las opciones disponibles (OneLake, Amazon S3, Azure Blob, etc.) y cerré el cuadro de diálogo sin crear ningún acceso directo, tal como se indicaba en el laboratorio.

> ![Opciones de acceso directo](img_case/10%20explore%20shorcuts.png)  
> ![Fuentes externas para shortcuts](img_case/11%20explore%20shortcut%20extrenal%20sources.png)

## IV. Carga de Archivos

### 5. Carga del archivo a una tabla Delta
Para poder consultar los datos con SQL, cargué el archivo CSV en una tabla. Desde la carpeta `Files/data`, hice clic en el menú del archivo `sales.csv` y seleccioné **Load to Tables > New table**. En el cuadro de diálogo, asigné el nombre **`sales`** a la tabla y confirmé la operación. La carga se completó y la tabla apareció en la carpeta **Tables** del explorador. Verifiqué los datos y también exploré los archivos subyacentes de la tabla (formato Parquet y carpeta `_delta_log`) mediante la opción **View files**.

> ![Opción de carga a tabla](img_case/12%20sale%20file%20load%20to%20table.png)  
> ![Progreso de la carga](img_case/13%20Sales%20file%20uploading%20to%20table.png)  
> ![Vista previa de la tabla cargada](img_case/14%20sales%20files%20in%20a%20table.png)  
> ![Archivos físicos de la tabla](img_case/15%20sales%20file%20view.png)

Formato Parquet: Almacenamiento columnar optimizado para análisis rápido y eficiente de grandes volúmenes de datos.

Subcarpeta _delta_log: Registro transaccional detallado (historial de cambios, inserciones, actualizaciones y eliminaciones).

Propósito: Garantizar atomicidad y consistencia (propiedades ACID), permitiendo consultas confiables, auditorías y control de versiones (viajes en el tiempo).

## V. Consultas a datos

### 6. Consulta mediante SQL Analytics Endpoint
En la parte superior derecha del lakehouse, cambié la vista de **Lakehouse** a **SQL analytics endpoint**. Esto abrió el punto de conexión SQL, desde el cual podía ejecutar consultas sobre las tablas. Creé una nueva consulta SQL con el siguiente código:

"""
SELECT Item, SUM(Quantity * UnitPrice) AS Revenue
FROM sales
GROUP BY Item
ORDER BY Revenue DESC;
"""


Ejecuté la consulta y obtuve los ingresos totales por producto, ordenados de mayor a menor. Los resultados se mostraron correctamente.

> ![Endpoint SQL del lakehouse](img_case/16.%20endpoint%20SQL%20to%20query%20sales%20table.png)  
> ![Inicio de nueva consulta SQL](img_case/17%20start%20querying%20sales%20table.png)  
> ![Resultados de la primera consulta](img_case/18%20results%20of%20the%20first%20query.png)  
> ![Diagrama visual de la consulta](img_case/19%20Visual%20query%20diagram.png)  
> ![Otra vista de la consulta visual](img_case/19%20Visual%20query%20from%20sales%20table.png)

### 7. Creación de una consulta visual (Power Query)
Para aprovechar las habilidades de Power Query, en el menú **New SQL query** seleccioné **New visual query**. Arrastré la tabla **sales** al editor visual. Luego, en el menú **Manage columns**, elegí **Choose columns** y seleccioné únicamente las columnas **SalesOrderNumber** y **SalesOrderLineNumber**. A continuación, en el menú **Transform**, apliqué **Group by** con los siguientes parámetros:

- **Group by**: SalesOrderNumber  
- **New column name**: LineItems  
- **Operation**: Count distinct values  
- **Column**: SalesOrderLineNumber  

Al ejecutar la consulta visual, el panel de resultados mostró el número de elementos por cada orden de venta.

> ![Selección de columnas](img_case/20%20choose%20columns%20.png)  
> ![Columnas seleccionadas](img_case/21%20columns%20selected.png)  
> ![Opción de agrupar en Transform](img_case/22%20select%20group%20by%20in%20transform%20option.png)  
> ![Configuración del Group by](img_case/23%20use%20of%20several%20filter.png)  
> ![Resultado final de la consulta visual](img_case/24%20result%20from%20visual%20query.png)

---

**Nota final:** Con estos pasos completé la creación del lakehouse, la ingesta de datos desde un archivo CSV, la carga a una tabla Delta, y la realización de consultas tanto SQL como visuales. El lakehouse está listo para ser utilizado en análisis más avanzados.

