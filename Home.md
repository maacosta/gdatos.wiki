# TP - Gestión de Datos
    gdatos wiki!

## Links de interes
* Tutoriales Git
 * http://rogerdudler.github.io/git-guide/
 * https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging
* Plugin Git para Visual Studio 2012
 * https://visualstudiogallery.msdn.microsoft.com/abafc7d6-dcaa-40f4-8a5e-d6724bdb980c

## Nomenclatura estandar de procedures para T-SQL
* https://www.mssqltips.com/sqlservertutorial/169/naming-conventions-for-sql-server-stored-procedures/
Ejemplo: 
* Entidad/Tabla: Rol
* Accion: Get (Obtener)
* Filtro: Id de la tabla Usuario
spGetRolByIdUser(@idUser int)

## Descripción general
Mediante este trabajo práctico se intenta simular la migración y remoción de un
viejo sistema de compra on-line.
Dicho sistema deberá permitir la administración de clientes que venden y
compran productos como así también empresas interesadas en publicar los artículos que
comercializan.
El sistema se encargará de realizar cálculos de valoración a los vendedores en
función de las calificaciones que otorgan los clientes, dicha información deberá estar
visible al momento de seleccionar un producto de la lista de publicaciones.
En primera instancia se desarrollará un prototipo bajo una aplicación escritorio
que permita conectarse en todo el país y una vez realizado el testeo de las principales
funcionalidades que se presentan a continuación, se pensará pasar a un entorno web y
aplicación Android.
Será necesario que las publicaciones manejen comisiones por publicación,
unidades vendidas y costos de envío, dado que ahí radica la mayor parte de la ganancia
para la empresa.
Debe tenerse en cuenta que el módulo de pago de artículos no estará presente en
este trabajo práctico, pero si será necesario llevar registro de las diferentes facturaciones
que se realicen, tanto para las comisiones de publicación, como de las comisiones por
venta y envío.