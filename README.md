# apibusiness-docs-contabilidad
Documentación del endpoint de búsqueda de nomenclatura contable de ApiBusiness — parámetros, respuesta y colección de Postman.

# Búsqueda de nomenclatura contable — `PA_bsc_Nomenclatura_Contable_2`

## Qué es

Endpoint de **solo lectura** para buscar/listar cuentas del catálogo de nomenclatura contable.

## Endpoint

```
GET /api/PaBscNomenclaturaContable2Ctrl
```

> El nombre de ruta sale del token `[controller]` sobre el nombre literal de la clase (`PaBscNomenclaturaContable2Ctrl`). Como el controller usa el sufijo legacy `Ctrl` en vez de `Controller`, ASP.NET Core no le recorta nada al armar la ruta — el nombre completo de la clase queda en la URL. Es distinto a los controllers nuevos (sufijo `Controller`), donde ese sufijo sí se recorta.

**Autenticación:** requiere JWT (`[Authorize]`). Sin token válido responde `401`.

## Parámetros (query string)

Todos van por query string (`[FromQuery]`), no hay body.

| Parámetro | Tipo | Obligatorio | Descripción |
|---|---|---|---|
| `pUserName` | string | **Sí** | Usuario que hace la consulta. Ver la nota de abajo — el endpoint lo recibe siempre, pero desde el código de la API no se puede confirmar si el stored procedure lo usa para filtrar resultados o solo para auditoría; eso vive del lado de SQL Server. |
| `pTipo_Nomenclatura` | int | **Sí** | Tipo de nomenclatura a consultar (catálogo interno de tipos). |
| `pCuenta_Detalle` | bool | **Sí** | `true`/`false`. Filtra por si la cuenta es de detalle (nivel más bajo, donde se contabiliza) o no. |
| `pEmpresa` | int | **Sí** | Empresa sobre la que se consulta. |
| `pCriterio_Busqueda` | string | No | Texto libre de búsqueda (nombre o id de cuenta, por ejemplo). Si se omite, se asume que trae todo el catálogo según los demás filtros. |

## Respuesta

Envelope estándar `ApiResponseModel<List<NomenclaturaContable2M>>` (ver `Models/Shared/ApiResponseM.cs`):

```jsonc
{
  "status": true,
  "message": "Operacion exitosa",
  "error": "",
  "storedProcedure": "PA_bsc_Nomenclatura_Contable_2",
  "parameters": { /* eco de los parametros enviados, para depuracion */ },
  "data": [ /* lista de NomenclaturaContable2M, ver abajo */ ],
  "timestamp": "2026-08-25T00:00:00Z",
  "version": "3.8.17",
  "releaseDate": "2026-08-11T09:11:00Z",
  "errorCode": ""
}
```

### `data[]` — `NomenclaturaContable2M`

| Campo | Tipo | Descripción |
|---|---|---|
| `cuenta` | short | Id interno de la cuenta. |
| `cuentaPadre` | short? | Id de la cuenta padre en la jerarquía. `null` si es una cuenta raíz. |
| `nivel` | short | Nivel de profundidad en la jerarquía (1 = raíz). |
| `raiz` | short | Id de la cuenta raíz de la que desciende. |
| `cuentaDetalle` | bool | Si es cuenta de detalle (se puede contabilizar directamente) o de agrupación. |
| `nombre` | string | Nombre/descripción de la cuenta. |
| `idCuenta` | string | Código de la cuenta (el que se usa como identificador visible, tipo "1.1.01"). |
| `cuentaPadreNom` | string? | Nombre de la cuenta padre, ya resuelto — evita un segundo llamado solo para mostrarlo. `null` si es raíz. |

## Errores

Igual que el resto del API, por `errorCode`:

| `errorCode` | Significado |
|---|---|
| `1-<n>` | Error de SQL Server (`n` es el número de error nativo). `status: false`. |
| `2` | Excepción en la lógica de la API (por ejemplo, un error de mapeo). `status: false`. |
| `3` | Falla de validación de modelo (`ModelState`), antes de llegar al controller. |
| `""` (vacío) | Todo bien. `status: true`. |


## Código

Las tres piezas que arman el endpoint, tal como están en el repo.

### Controller — `Controllers/Mantenimiento/Nomenclatura Contable/PaBscNomenclaturaContable2Ctrl.cs`

```csharp
using ApiBusiness.Connection;
using ApiBusiness.Model.Shared;
using ApiBusiness.Models.Response.Contabilidad.Mantenimiento;
using ApiBusiness.Servicios;
using Dapper;
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Http;
using Microsoft.AspNetCore.Mvc;
using System;
using System.Data;
using System.Data.SqlClient;

namespace ApiBusiness.Controllers.Contabilidad
{
    [Route("api/[controller]")]
    [ApiController]
    public class PaBscNomenclaturaContable2Ctrl(IConfiguration configuration) : ControllerBase
    {
        private readonly MantenimientoService _mantenimientoService = new(configuration);

        [Authorize]
        [HttpGet]
        public async Task<ActionResult> ListarNomenclatura(
            [FromQuery] string pUserName,
            [FromQuery] int pTipo_Nomenclatura,
            [FromQuery] bool pCuenta_Detalle,
            [FromQuery] int pEmpresa,
            [FromQuery] string? pCriterio_Busqueda
            )
        {

            ApiResponseModel<List<NomenclaturaContable2M>> response =
                            await _mantenimientoService.PA_bsc_Nomenclatura_Contable_2(
                                pUserName
                                , pTipo_Nomenclatura
                                , pCuenta_Detalle
                                , pEmpresa
                                , pCriterio_Busqueda);

            if (response.Status)
                return Ok(response);

            return BadRequest(response);
        }
    }
}
```

### Servicio — `Servicios/MantenimientoService.cs` (método `PA_bsc_Nomenclatura_Contable_2`)

```csharp
public async Task<ApiResponseModel<List<NomenclaturaContable2M>>> PA_bsc_Nomenclatura_Contable_2(
    string pUserName,
    int pTipo_Nomenclatura,
    bool pCuenta_Detalle,
    int pEmpresa,
    string? pCriterio_Busqueda
)
{
    //Nombre del procedimeinto alamacenado
    string storeProcedure = "PA_bsc_Nomenclatura_Contable_2";

    var parameters = new SqlParameter[]
    {
        new("@pUserName", SqlDbType.VarChar, 30) { Value = pUserName },
        new("@pTipo_Nomenclatura", SqlDbType.TinyInt) { Value = pTipo_Nomenclatura },
        new("@pCuenta_Detalle", SqlDbType.Bit) { Value = pCuenta_Detalle },
        new("@pEmpresa", SqlDbType.TinyInt) { Value = pEmpresa },
        new("@pCriterio_Busqueda", SqlDbType.VarChar, 200) { Value = pCriterio_Busqueda ?? (object)DBNull.Value },
        new("@pResultado", SqlDbType.Bit) { Direction = ParameterDirection.Output },
        new("@pMensaje", SqlDbType.VarChar, -1) { Direction = ParameterDirection.Output },
    };

    //consumo y respuesta del procedimiento
    return await ExecuteStoredProcedureAsync(storeProcedure, NomenclaturaContable2M.MapToModel, parameters);
}
```

Nota: `pTipo_Nomenclatura` y `pEmpresa` llegan como `int` desde el controller pero se mandan al SP como `SqlDbType.TinyInt` — SQL Server los convierte al vuelo mientras el valor quepa en el rango de `tinyint` (0-255).

### Modelo de respuesta — `Models/Response/Contabilidad/Mantenimiento/NomenclaturaContable2M.cs`

```csharp
using ApiBusiness.Utilidades;
using System.Data.SqlClient;

namespace ApiBusiness.Models.Response.Contabilidad.Mantenimiento
{
    public class NomenclaturaContable2M
    {
        public short Cuenta { get; set; }
        public short? Cuenta_Padre { get; set; }
        public short Nivel { get; set; }
        public short Raiz { get; set; }
        public bool Cuenta_Detalle { get; set; }
        public string Nombre { get; set; }
        public string Id_Cuenta { get; set; }
        public string? Cuenta_Padre_Nom { get; set; }
        public static NomenclaturaContable2M MapToModel(SqlDataReader reader)
        {
            return new NomenclaturaContable2M()
            {
                Cuenta = reader.GetValueOrDefault<short>("Cuenta"), //Acceso por nombre
                Cuenta_Padre = reader.GetValueOrDefault<short?>("Cuenta_Padre"), //Acceso por nombre
                Nivel = reader.GetValueOrDefault<short>("Nivel"), //Acceso por nombre
                Raiz = reader.GetValueOrDefault<short>("Raiz"), //Acceso por nombre
                Cuenta_Detalle = reader.GetValueOrDefault<bool>("Cuenta_Detalle"), //Acceso por nombre
                Nombre = reader.GetValueOrDefault<string>("Nombre"), //Acceso por nombre
                Id_Cuenta = reader.GetValueOrDefault<string>("Id_Cuenta"), //Acceso por nombre
                Cuenta_Padre_Nom = reader.GetValueOrDefault<string?>("Cuenta_Padre_Nom")
            };
        }

    }
}
```



## Ejemplo de uso

```
GET /api/PaBscNomenclaturaContable2Ctrl?pUserName=jperez&pTipo_Nomenclatura=1&pCuenta_Detalle=false&pEmpresa=1&pCriterio_Busqueda=caja
Authorization: Bearer <token JWT>
```

Ver la colección de Postman en `POSTMAN/ApiBusiness_Nomenclatura_Contable.postman_collection.json` para un ejemplo completo, con parámetros documentados uno por uno y una respuesta de ejemplo guardada.
