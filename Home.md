# Documentación API RIS/PACS

Bienvenido a la documentación oficial de la API de integración RIS/PACS. Esta API permite a sistemas externos como HIS, EMR o aplicaciones clínicas conectarse con nuestra plataforma para enviar, consultar y gestionar estudios de imagen médica.

## ¿Qué es esta API?

Esta API proporciona endpoints RESTful para:

- Crear órdenes de estudio desde un HIS
- Consultar el estado de los estudios realizados
- Subir reportes radiológicos
- Asociar pacientes, modalidades y médicos
- Obtener imágenes y metadatos DICOM (opcional)

## ¿A quién está dirigida?

Esta documentación está destinada a desarrolladores e integradores que desean conectar un sistema HIS o similar con nuestra plataforma RIS/PACS.

## ¿Qué puedes hacer con esta API?

- Integrar tu HIS para enviar órdenes de estudio
- Consultar worklist y estudios por accession number o patient ID
- Cargar reportes radiológicos vía API
- Asociar médicos referidores y radiólogos
- Consultar el estado del reporte

## Autenticación

La API utiliza **Bearer Token** para autenticación.  
Consulta la sección [[Autenticación]] para detalles sobre cómo obtener y usar tu token.

## Navegación de la documentación

- [[Autenticación]] – Cómo autenticarse con la API
- [[Órdenes de estudio (Worklist)]] – Crear y consultar órdenes
- [[Estudios]] – Obtener detalles de los estudios
- [[Reportes]] – Enviar y consultar reportes radiológicos
- [[Errores comunes]] – Códigos de error y respuestas estándar
- [[Ejemplos de uso]] – Requests y responses típicos en JSON

---

Si necesitas asistencia técnica o tienes dudas sobre la integración, puedes escribirnos a: support@dicomline.com
