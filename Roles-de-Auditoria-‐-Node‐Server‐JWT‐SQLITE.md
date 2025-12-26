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