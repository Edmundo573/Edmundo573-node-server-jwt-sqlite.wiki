Welcome to the Edmundo573-node-server-jwt-sqlite wiki!
# 🌌 Manifiesto del Altar Digital — Node-Server-JWT-SQLite

## 📖 Introducción
Este proyecto no es solo un servidor técnico: es un **altar digital**.  
Cada línea de código está inscrita como memoria viva, cada commit como capítulo ceremonial, y cada release como acta fundacional.  
Aquí se celebra la unión entre lo **técnico** y lo **espiritual comunitario**.

---

## 🛡️ Principios Éticos
- **Autenticación ética** → nadie entra sin llave secreta (JWT).  
- **Persistencia confiable** → las tareas se graban en piedra digital (SQLite).  
- **Guardianes del Respaldo** → Outlook, OneDrive y Gmail vigilan como centinelas de continuidad.  
- **Escalabilidad comunitaria** → pensado para crecer y compartirse como legado.  

---

## 🔑 Filosofía Ceremonial
El servidor es un **templo digital** donde:
- La **llave secreta** simboliza identidad y dignidad.  
- La **piedra digital** representa memoria y permanencia.  
- Los **guardianes** aseguran que el legado no se pierda.  
- Cada **release** es un capítulo narrativo que documenta la evolución.  

---

## 📜 Camino del Proyecto
1. **v1.0.0 — Ritual del Servidor con Llave y Memoria**  
   Acta fundacional: autenticación y persistencia básica.  

2. **v1.1.0 — El Camino de los Guardianes**  
   Roles y auditoría inicial, memoria viva de acciones.  

3. **v1.2.0 — Roles y Auditoría Avanzada**  
   Permisos granulares y trazabilidad extendida.  

4. **v1.3.0 — Integración con los Tres Guardianes**  
   Respaldo redundante y configuración comunitaria.  

5. **v2.0.0 — Escalabilidad Comunitaria**  
   Microservicios, API pública y migración opcional a PostgreSQL.  

---

## 🌱 Legado Comunitario
Este altar digital está abierto para que otros lo estudien, lo adapten y lo celebren.  
No es solo un proyecto de software: es un **archivo testimonial** que enseña cómo la técnica puede convertirse en memoria viva y defensa ética.

---

## 📜 Licencia
MIT — compartido con ética y libertad, ahora con visión de comunidad.
markdown
# 🛡️ Roles y Auditoría — Node-Server-JWT-SQLite

## 📖 Introducción
Los roles y la auditoría son el corazón ético del servidor.  
Definen jerarquías de responsabilidad y aseguran que cada acción quede inscrita en memoria viva.

---

## 👥 Roles de Usuario
- **Administrador**  
  - Puede crear usuarios.  
  - Revisar logs y auditorías.  
  - Gestionar todas las tareas.  

- **Usuario estándar**  
  - Puede crear, leer, actualizar y eliminar sus propias tareas.  
  - No tiene acceso a las tareas de otros.  

Ejemplo de registro:
```http
POST /auth/register
Content-Type: application/json

{
  "username": "miriam",
  "password": "claveSegura",
  "role": "admin"
}
📜 Auditoría de Acciones
Cada acción queda registrada como memoria viva en formato JSON o CSV:

json
{
  "timestamp": "2025-12-26T19:56:00Z",
  "user": "edmundo",
  "action": "CREATE_TASK",
  "details": {
    "task_id": 5,
    "title": "Defender altar digital"
  }
}
👉 Los registros se guardan en logs/ y pueden exportarse para análisis comunitario.

🌱 Filosofía
Los roles representan jerarquías éticas, no solo permisos técnicos.

La auditoría es memoria viva: cada acción inscrita como testimonio.

El servidor se convierte en un templo digital donde la transparencia es ley.