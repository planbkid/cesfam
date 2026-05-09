# TODO: Integrar funcionalidades con permisos por rol en dashboards

## 1. Gestión centralizada de documentos administrativos (docs app)
- [ ] Crear modelo Document en docs/models.py con campos: title, file, uploaded_by, approved, etc.
- [ ] Implementar vistas en docs/views.py: list_documents, upload_document, edit_document, approve_document con checks de rol
  - Dirección: acceso total
  - Subadmin: subir, editar, organizar
  - Subclinic: acceso a documentos relevantes
  - Funcionario: solo lectura
- [ ] Crear docs/urls.py con rutas para las vistas
- [ ] Actualizar templates de dashboard para enlazar a documentos según rol

## 2. Publicación de comunicados internos (comms app)
- [ ] Crear modelo Announcement en comms/models.py con campos: title, content, author, published_date, etc.
- [ ] Implementar vistas en comms/views.py: list_announcements, create_announcement, edit_announcement con checks de rol
  - Dirección: publicar institucionales
  - Subadmin: publicar administrativos/técnicos
  - Subclinic: publicar de área si requerido
  - Funcionario: solo lectura
- [ ] Crear comms/urls.py
- [ ] Enlazar en dashboards

## 3. Acceso a calendario de actividades (calendarapp)
- [ ] Crear modelo Event en calendarapp/models.py con campos: title, date, description, created_by, etc.
- [ ] Implementar vistas: list_events, create_event, edit_event, delete_event con permisos
  - Dirección: crear/modificar institucionales
  - Subadmin: agregar/editar/eliminar internos
  - Subclinic: agregar de área, ver completo
  - Funcionario: solo visualización
- [ ] Crear calendarapp/urls.py
- [ ] Enlazar en dashboards

## 4. Espacios de comunicación interna (Tablón digital) - probablemente en comms o nueva app
- [ ] Crear modelo BulletinPost en comms/models.py o nueva app
- [ ] Vistas: list_posts, create_post con permisos
  - Dirección: publicar generales
  - Subadmin: gestionar tablón
  - Subclinic: publicar de área
  - Funcionario: solo lectura
- [ ] URLs
- [ ] Enlazar en dashboards

## 5. Actualizar templates de dashboard
- [ ] dashboard_direccion.html: enlaces a todas las funcionalidades con acceso total
- [ ] dashboard_subadmin.html: enlaces a gestión docs, comunicados, calendario, tablón
- [ ] dashboard_subclinic.html: enlaces limitados según permisos
- [ ] dashboard_funcionario.html: enlaces solo de lectura

## 6. Pruebas y ajustes
- [ ] Probar permisos en vistas
- [ ] Verificar enlaces en templates
- [ ] Ajustes finales
