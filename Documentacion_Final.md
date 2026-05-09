# Documentacion Final del Proyecto CESFAM Intranet

## Propuesta de valor y alineacion
- Solucion web interna para gestionar solicitudes de vacaciones y gestion de personal, con flujos separados por rol (Direccion, Subdireccion Clinica, Subdireccion Administrativa, Funcionario).
- Reduce tiempos y errores en aprobaciones, ofrece trazabilidad de solicitudes y vista personalizada por rol.
- Autenticacion con usuario/clave y hashing seguro; roles controlan acceso y acciones.

## Funcionalidad y caracteristicas tecnicas
- Roles y vistas especificas: `direccion`, `subclinic`, `subadmin`, `funcionario` (modelo `accounts.User` con `role`).
- Flujo de vacaciones (`dashboard` app):
  - Funcionario: crea solicitudes (`request_vacation`), ve historial (`my_vacation_requests`).
  - Subadmin: lista pendientes iniciales y aprueba/rechaza preliminar (`subadmin_approve_vacation`).
  - Direccion: aprueba/rechaza final (`approve_vacation`).
  - Filtros por estado en `list_vacation_requests`; trazabilidad de aprobadores/fechas.
- Seguridad:
  - Autenticacion Django; contrasenas hasheadas automaticamente.
  - Variables de entorno para `SECRET_KEY`, `DEBUG`, `ALLOWED_HOSTS`, `DJANGO_DB_PATH` en `intranet/intranet/settings.py`.
  - Boton de cambio de tema (oscuro/claro) persistente via `localStorage` en `dashboard/base.html`.
- Datos de prueba creados: usuarios `direccion`, `subclinic`, `subadmin`, `funcionario` con clave `123456` (hash en `db.sqlite3`).
- Stack: Django 5.1, SQLite por defecto; Bootstrap 5 para UI.

## Adherencia a normativas y estandares
- Uso de Django con middleware de seguridad por defecto (CSRF, sessions, auth).
- Buenas practicas de configuracion: secretos y hosts por variables de entorno; DEBUG configurable.
- Rutas organizadas por app, `templates` centralizados; convenciones de Django (apps, models, views, urls).
- Preparado para migrar a Argon2 (instalar `argon2-cffi` y agregar `PASSWORD_HASHERS` priorizando Argon2).

## Plan de mantencion
- Seguridad y dependencias: actualizar paquetes y parches mensualmente; rotar `SECRET_KEY` y credenciales si cambian los entornos.
- Base de datos: respaldar `db.sqlite3` antes de despliegues; plan de migracion a Postgres si se requiere concurrencia/escala.
- Monitoreo: revisar logs de errores semanalmente; habilitar logging a archivo/servicio externo en produccion.
- UI/UX: test rapido tras cambios de Bootstrap o temas; validar cambio de tema y vistas por rol.
- Operacion: ejecutar `python manage.py check` y `python manage.py migrate` en cada release; `collectstatic` si se usa servidor estatico.
- Responsables sugeridos: 1 admin de sistema (despliegue/backups), 1 owner de producto (roles/datos), 1 dev (correcciones/evolucion).

## Demostracion y presentacion (guia)
- Preparacion rapida:
  - Activar entorno: `python -m venv .winvenv && .\.winvenv\Scripts\Activate.ps1` (Windows) o `source .venv/bin/activate` (WSL).
  - Instalar Django si falta: `pip install Django==5.1.13`.
  - Ejecutar: `cd intranet && python manage.py runserver`.
  - Entrar a http://127.0.0.1:8000 con `direccion` / `123456` (o el rol a mostrar).
- Script de demo:
  1. Login como `funcionario`, crear solicitud de vacaciones.
  2. Login como `subadmin`, aprobar/rechazar preliminar.
  3. Login como `direccion`, aprobar/rechazar final; ver lista y estados.
  4. Mostrar cambio de tema oscuro/claro en la barra superior.
  5. Resaltar que contrasenas van hasheadas y secretos por variables de entorno.
- Visuales: dashboards por rol, cards con gradiente, tipografia Manrope, toggle de tema.

## Exposicion oral y defensa (puntos clave)
- Justificar decisiones: roles separados para control granular; uso de Django para seguridad integrada; variables de entorno para proteger secretos.
- Explicar flujo completo y trazabilidad (quien aprobo y cuando).
- Responder sobre escalabilidad: migrar a Postgres y Gunicorn/Nginx sin cambiar logica; `STATIC_ROOT` y `collectstatic` para produccion.
- Mencionar mantenibilidad: plan de updates, backups, y pruebas rapidas tras cambios.
