# API de Gestión de Worklist DICOM

## Introducción

La API de Worklist DICOM permite gestionar listas de trabajo para estudios de imágenes médicas. Está diseñada para ser utilizada por sistemas de adquisición de imágenes (modalidades) como CT, MR, XA, etc., que necesitan obtener información de pacientes y estudios programados.

## Autenticación

La API utiliza autenticación basada en API Key.

**Encabezado requerido:**
```
X-API-Key: {tu_api_key}
Content-Type: application/json
```

**Nota:** Reemplaza `{tu_api_key}` con tu clave API válida. La clave API debe tener los permisos necesarios para acceder a los recursos solicitados.

## Endpoints

### 1. Obtener lista de trabajos

Obtiene una lista paginada de trabajos programados.

**Método:** `GET`  
**URL:** `/v2/worklists`  
**Parámetros de consulta:**
- `page` (opcional): Número de página (por defecto: 1)
- `per-page` (opcional): Cantidad de ítems por página (por defecto: 20)
- `sort` (opcional): Campo para ordenar (ej: `exam_date_and_time` o `-exam_date_and_time` para orden descendente)
- `filter[field]` (opcional): Filtrado por campos específicos (ej: `filter[modality]=CT`)

**Respuestas:**
- `200 OK`: Lista de trabajos obtenida correctamente
- `401 Unauthorized`: Token inválido o no proporcionado
- `403 Forbidden`: No tiene permisos para acceder al recurso

**Ejemplo de respuesta exitosa (200 OK):**
```json
{
  "data": [
    {
      "id": 123,
      "accession_number": "20230725001",
      "patient_id": "P123456",
      "surname": "GONZALEZ",
      "forename": "JUAN",
      "title": "SR.",
      "sex": "M",
      "date_of_birth": "1980-05-15",
      "referring_physician": "DRA. PEREZ, MARIA",
      "performing_physician": "DR. LOPEZ, CARLOS",
      "modality": "CT",
      "exam_date_and_time": "2023-07-25 14:30:00",
      "exam_room": "SALA 1",
      "exam_description": "CEREBRO SIN CONTRASTE",
      "study_instance_uid": "1.2.840.113681.1.1",
      "hospital_name": "HOSPITAL CENTRAL",
      "scheduled_aet": "MODALIDAD1",
      "status": "SCHEDULED",
      "created_at": "2023-07-24 10:15:00",
      "updated_at": "2023-07-24 10:15:00"
    }
  ],
  "_meta": {
    "totalCount": 15,
    "pageCount": 2,
    "currentPage": 1,
    "perPage": 10
  },
  "_links": {
    "self": {
      "href": "http://api.example.com/v2/worklists?page=1"
    },
    "next": {
      "href": "http://api.example.com/v2/worklists?page=2"
    },
    "last": {
      "href": "http://api.example.com/v2/worklists?page=2"
    }
  }
}
```

### 2. Obtener un trabajo específico

Obtiene los detalles de un trabajo específico por su ID.

**Método:** `GET`  
**URL:** `/v2/worklists/{id}`  
**Parámetros de ruta:**
- `id` (requerido): ID único del trabajo

**Respuestas:**
- `200 OK`: Trabajo obtenido correctamente
- `401 Unauthorized`: Token inválido o no proporcionado
- `403 Forbidden`: No tiene permisos para acceder al recurso
- `404 Not Found`: El trabajo no existe o no tiene acceso

**Ejemplo de solicitud:**
```
GET /v2/worklists/123
```

**Ejemplo de respuesta exitosa (200 OK):**
```json
{
  "id": 123,
  "accession_number": "20230725001",
  "patient_id": "P123456",
  "surname": "GONZALEZ",
  "forename": "JUAN",
  "title": "SR.",
  "sex": "M",
  "date_of_birth": "1980-05-15",
  "referring_physician": "DRA. PEREZ, MARIA",
  "performing_physician": "DR. LOPEZ, CARLOS",
  "modality": "CT",
  "exam_date_and_time": "2023-07-25 14:30:00",
  "exam_room": "SALA 1",
  "exam_description": "CEREBRO SIN CONTRASTE",
  "study_instance_uid": "1.2.840.113681.1.1",
  "hospital_name": "HOSPITAL CENTRAL",
  "scheduled_aet": "MODALIDAD1",
  "status": "SCHEDULED",
  "created_at": "2023-07-24 10:15:00",
  "updated_at": "2023-07-24 10:15:00"
}
```

### 3. Crear un nuevo trabajo

Crea un nuevo trabajo en la worklist.

**Método:** `POST`  
**URL:** `/v2/worklists`  
**Cuerpo de la solicitud (JSON):**

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| accession_number | string | Sí | Número de acceso del estudio (máx. 16 caracteres) |
| patient_id | string | Sí | Identificador del paciente (máx. 64 caracteres) |
| surname | string | Sí | Apellido del paciente (máx. 64 caracteres) |
| forename | string | Sí | Nombre del paciente (máx. 64 caracteres) |
| title | string | No | Título (ej: SR., SRA., DR., DRA.) (máx. 16 caracteres) |
| sex | string | No | Sexo (M/F) |
| date_of_birth | string | No | Fecha de nacimiento (YYYY-MM-DD) |
| referring_physician | string | No | Médico referente (máx. 64 caracteres) |
| performing_physician | string | No | Médico que realiza el estudio (máx. 64 caracteres) |
| modality | string | Sí | Modalidad (CR, CT, MR, US, XA, RF, DX, MG, NM, PT) |
| exam_date_and_time | string | Sí | Fecha y hora del estudio (YYYY-MM-DD HH:MM:SS) |
| exam_room | string | No | Sala de examen (máx. 32 caracteres) |
| exam_description | string | No | Descripción del examen (máx. 128 caracteres) |
| study_instance_uid | string | No | UID de instancia del estudio (máx. 64 caracteres) |
| procedure_id | string | No | ID del procedimiento (máx. 64 caracteres) |
| procedure_step_id | string | No | ID del paso del procedimiento (máx. 64 caracteres) |
| hospital_name | string | No | Nombre del hospital (máx. 128 caracteres) |
| scheduled_aet | string | Sí | Título AE programado (máx. 64 caracteres) |
| status | string | No | Estado (SCHEDULED, IN_PROGRESS, COMPLETED, CANCELED) |

**Respuestas:**
- `201 Created`: Trabajo creado exitosamente
- `400 Bad Request`: Datos de entrada inválidos
- `401 Unauthorized`: Token inválido o no proporcionado
- `403 Forbidden`: No tiene permisos para crear trabajos
- `422 Unprocessable Entity`: Error de validación

**Ejemplo de solicitud:**
```json
{
  "accession_number": "20230725002",
  "patient_id": "P654321",
  "surname": "MARTINEZ",
  "forename": "ANA",
  "title": "SRA.",
  "sex": "F",
  "date_of_birth": "1985-10-20",
  "modality": "MR",
  "exam_date_and_time": "2023-07-26 09:00:00",
  "exam_description": "COLUMNA LUMBAR",
  "referring_physician": "DRA. GARCIA, LAURA",
  "scheduled_aet": "MODALIDAD2",
  "status": "SCHEDULED"
}
```

**Ejemplo de respuesta exitosa (201 Created):**
```json
{
  "id": 124,
  "accession_number": "20230725002",
  "patient_id": "P654321",
  "surname": "MARTINEZ",
  "forename": "ANA",
  "title": "SRA.",
  "sex": "F",
  "date_of_birth": "1985-10-20",
  "modality": "MR",
  "exam_date_and_time": "2023-07-26 09:00:00",
  "exam_description": "COLUMNA LUMBAR",
  "referring_physician": "DRA. GARCIA, LAURA",
  "scheduled_aet": "MODALIDAD2",
  "status": "SCHEDULED",
  "created_at": "2023-07-25 11:30:00",
  "updated_at": "2023-07-25 11:30:00"
}
```

### 4. Actualizar un trabajo existente

Actualiza un trabajo existente en la worklist.

**Método:** `PUT` o `PATCH`  
**URL:** `/v2/worklists/{id}`  
**Parámetros de ruta:**
- `id` (requerido): ID único del trabajo a actualizar

**Cuerpo de la solicitud (JSON):**
Los mismos campos que en la creación, pero todos son opcionales.

**Respuestas:**
- `200 OK`: Trabajo actualizado correctamente
- `400 Bad Request`: Datos de entrada inválidos
- `401 Unauthorized`: Token inválido o no proporcionado
- `403 Forbidden`: No tiene permisos para actualizar el trabajo
- `404 Not Found`: El trabajo no existe o no tiene acceso
- `422 Unprocessable Entity`: Error de validación

### 5. Eliminar un trabajo

Elimina un trabajo de la worklist.

**Método:** `DELETE`  
**URL:** `/v2/worklists/{id}`  
**Parámetros de ruta:**
- `id` (requerido): ID único del trabajo a eliminar

**Respuestas:**
- `204 No Content`: Trabajo eliminado correctamente
- `401 Unauthorized`: Token inválido o no proporcionado
- `403 Forbidden`: No tiene permisos para eliminar el trabajo
- `404 Not Found`: El trabajo no existe o no tiene acceso

## Códigos de estado

| Código | Significado |
|--------|-------------|
| 200 | OK - Solicitud exitosa |
| 201 | Created - Recurso creado exitosamente |
| 204 | No Content - Recurso eliminado exitosamente |
| 400 | Bad Request - Solicitud incorrecta |
| 401 | Unauthorized - Autenticación requerida |
| 403 | Forbidden - No tiene permisos |
| 404 | Not Found - Recurso no encontrado |
| 422 | Unprocessable Entity - Error de validación |
| 500 | Internal Server Error - Error del servidor |

## Estados de Worklist

| Estado | Descripción |
|--------|-------------|
| SCHEDULED | El estudio está programado |
| IN_PROGRESS | El estudio está en progreso |
| COMPLETED | El estudio se ha completado |
| CANCELED | El estudio ha sido cancelado |

## Modalidades soportadas

- CR - Radiografía Computarizada
- CT - Tomografía Computarizada
- MR - Resonancia Magnética
- US - Ultrasonido
- XA - Angiografía de rayos X
- RF - Fluoroscopía de rayos X
- DX - Radiografía Digital
- MG - Mamografía
- NM - Medicina Nuclear
- PT - Tomografía por Emisión de Positrones

## Recomendaciones

1. **Validación de datos**: Asegúrese de que todos los campos requeridos estén presentes y sean válidos antes de realizar una solicitud.
2. **Manejo de errores**: Implemente lógica para manejar códigos de error y reintentar solicitudes fallidas cuando sea apropiado.
3. **Seguridad**: Nunca exponga tokens de autenticación en el código del cliente.
4. **Paginación**: Utilice los parámetros de paginación para manejar grandes conjuntos de datos.
5. **Filtrado**: Aproveche los filtros para recuperar solo los datos necesarios.

## Soporte

Para asistencia técnica, contacte a nuestro equipo de soporte en soporte@dicomline.com o visite nuestro portal de ayuda en https://soporte.dicomline.com
