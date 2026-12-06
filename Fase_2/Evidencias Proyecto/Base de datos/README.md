# Base de datos de la plataforma

Evidencias de la base de datos de la plataforma de gestión de ventas integrada con SAP Business One.

| Archivo | Qué contiene |
|---|---|
| [Modelo de datos.md](Modelo%20de%20datos.md) | Diagramas entidad-relación por módulo (GitHub los dibuja en la página), resumen de tablas, catálogos de estados, reglas de integridad y diccionario de datos con cada campo, tipo, obligatoriedad y significado. |
| [plataforma_demo.sql](plataforma_demo.sql) | Respaldo de PostgreSQL 16 con el esquema completo (16 migraciones propias de Django) y datos ficticios de demostración. |

## Resumen

- **Motor:** PostgreSQL en producción; SQLite en desarrollo y pruebas.
- **Esquema:** 29 tablas propias de la plataforma, 4 tablas de relación y las tablas estándar de
  Django. Se crea y versiona con las migraciones de Django de cada módulo.
- **Módulos:** usuarios, roles y permisos · solicitudes de código · gestión comercial (cotizaciones,
  notas de venta, comisiones y envío de documentos por correo) · posventa · notificaciones y
  trazabilidad · integración con SAP.
- **Datos de SAP:** productos, clientes y stock no se copian a esta base; se consultan en línea en
  SAP Business One (ver *Mapa de tablas SAP - Service Layer y API* en la carpeta anterior).

## Datos del respaldo

Todos los datos son **ficticios**: 19 usuarios de demostración, solicitudes de código,
8 cotizaciones, 16 notas de venta, casos de posventa y los 624 documentos del simulador de SAP
(Marsella y Asland). No contiene datos reales de la empresa.

Las contraseñas de los usuarios **se quitaron** antes de publicar el respaldo: quedaron con un
valor que Django reconoce como «sin contraseña», así que nadie puede iniciar sesión con estos datos.

## Cómo restaurarlo

```bash
createdb -U postgres plataforma
psql -U postgres -d plataforma -f plataforma_demo.sql
```

Para entrar a la plataforma con esta base, asigna una contraseña nueva al usuario que quieras usar
(desde la carpeta del código del proyecto):

```bash
python manage.py changepassword admin
```

## Documentos relacionados (carpeta anterior)

- *Modelo de datos.docx* y *Modelo de datos y arquitectura actualizados.docx*
- *Mapa de tablas SAP - Service Layer y API.docx*
- *Arquitectura - 4+1.docx* y *Diagramas UML.docx*
