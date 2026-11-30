# Convenciones del listado de inspecciones

## Paginación

- `GET /api/v1/inspecciones` recibe los parámetros en la consulta, sin cuerpo. `page` es un entero desde `1` y su valor por defecto es `1`. `size` es un entero entre `1` y `100`, con un valor por defecto de `20`.
- `turnoId` es opcional. Si se envía, debe ser un entero positivo y coincidir exactamente con el turno de la inspección. Por ejemplo, `turnoId=123` acota la consulta al turno usado en el ejemplo del contrato de E1. [Referencia del PFC RTV, §10](https://github.com/BryanLomb/GA-TL-02-FORM---Taller-Dise-o-de-Arquitectura-de-Microservicios-para-el-PFC/blob/1f3ccab8737cd7a5bd065d22c29b0283f392bc2d/PFC-RTV-referencia-completa-para-GLMR.md#10-flujo-principal-y-contrato-rest-completo)
- Se filtra primero y se ordena por `inspeccionId` ascendente antes de seleccionar la página. Para recorrer el listado, el cliente incrementa `page` y conserva el mismo `size` y filtro. Las altas y bajas entre peticiones pueden desplazar registros entre páginas.
- La respuesta incluye `items` y `pagination` con `page`, `size` y `hasNext`. Para calcular `hasNext`, el servicio puede pedir un registro adicional al repositorio con el mismo filtro y orden. Devuelve hasta `size` registros y marca `hasNext` si leyó el adicional. Esta implementación evita calcular el total para cada página. La separación de resultados y metadatos sigue el patrón descrito para la paginación por página. [Stocker y Zimmermann, 2023, DOI 10.1145/3628034.3628073, §3.3](https://interface-refactoring.github.io/assets/APIRefactoringToPatternsEuroPLoP2023.pdf)
- Una consulta válida sin coincidencias o fuera de la última página devuelve `200`, `items: []` y `hasNext: false`. Una entrada como `size=101` devuelve `400`. El caso de `404` requerido por el taller queda pendiente de consulta con el docente. [RFC 9110, §§15.3.1, 15.5.1 y 15.5.5](https://www.rfc-editor.org/rfc/rfc9110.html#name-status-codes)

## Ejemplos compartidos con Postman

La URL de listado y creación en Postman usa `{{baseUrl}}/api/v1/inspecciones`. El entorno de Carlos apunta a `http://127.0.0.1:8080`, el Gateway local declarado en el contrato, con el origen sin `/api/v1` ni barra final. `token` se exporta vacío. La captura de la primera importación muestra el puerto `8082` que usaba el servicio de Inspecciones en E1. [Contrato OpenAPI en curso](api/openapi.yaml) · [Referencia del PFC RTV, §13](https://github.com/BryanLomb/GA-TL-02-FORM---Taller-Dise-o-de-Arquitectura-de-Microservicios-para-el-PFC/blob/1f3ccab8737cd7a5bd065d22c29b0283f392bc2d/PFC-RTV-referencia-completa-para-GLMR.md#13-tecnologías-y-ejecución-local)

| Ejemplo OpenAPI | Consulta en Postman | Respuesta esperada |
|---|---|---|
| `consultaPorTurno` | `page=1&size=20&turnoId=123` | Una inspección `INICIADA`, `hasNext: false`. |
| `consultaSinCoincidencias` | `page=1&size=20&turnoId=999` | `items: []`, `hasNext: false`. |
| `consultaConPaginaSiguiente` | `page=1&size=1` | Una inspección, `hasNext: true`. |

Al consolidar, se compara cada ejemplo guardado con su operación en OpenAPI, incluidos los valores de la solicitud, el estado HTTP y el cuerpo de respuesta. El valor `size=101` sirve para verificar el rechazo por rango cuando se haya integrado el cuerpo común de error. [Kim et al., 2023, DOI 10.1145/3597926.3598131](https://profs.scienze.univr.it/~ceccato/papers/2023/issta2023.pdf)

## Integración del contrato y la colección

`docs/api/endpoints/carlos.yaml` es un fragmento de `paths`. Para integrarlo, se incorpora la operación `get` bajo `/api/v1/inspecciones` en el contrato raíz, junto con las demás operaciones de esa ruta. Las referencias `Inspeccion` y `Error` apuntan a los componentes compartidos del contrato raíz. Los nombres se cotejan con los componentes publicados por Bryan y Eduardo. Una vez acordada la protección del listado con Eduardo, se aplica el esquema Bearer a la operación, se documenta `401` y se enlaza la autenticación de Postman a `{{token}}` si corresponde.

La [colección de integración](api/postman/rtv-inspecciones.postman_collection.json) reúne el listado y la creación. La solicitud de Bryan conserva `Idempotency-Key`, su configuración Bearer con `{{token}}` y los ejemplos `201` (registro nuevo) y `200` (reintento con el mismo turno y la misma clave). Al incorporar la consulta por ID, la actualización y la eliminación, se cotejan las cinco solicitudes con el contrato consolidado. [Aporte de creación](api/endpoints/bryan.yaml) · [Postman, exportación de datos](https://learning.postman.com/latest-v-12/docs/getting-started/importing-and-exporting/exporting-data)
