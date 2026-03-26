# 🔐 Fundamentos de Seguridad en Desarrollo

Guía básica para entender conceptos clave de seguridad en sistemas, enfocada en principiantes y con ejemplos prácticos.

---

## 🧩 1. Conceptos base

| Concepto | Definición simple | Nivel técnico breve | Ejemplo real |
|---|---|---|---|
| **Permissions** | Son los permisos que indican qué puede hacer un usuario. | Se implementan con roles y reglas de acceso (RBAC/ACL). | Un usuario puede ver datos, pero no editarlos. |
| **Password segura** | Es una contraseña difícil de adivinar. | Debe ser larga, compleja y almacenada con hashing. | `Gat0$Azul!2026` |
| **Vulnerabilidad** | Es una falla que puede ser explotada. | Error en código, configuración o diseño que permite ataques. | No validar inputs en un formulario. |
| **Intrusión** | Acceso no autorizado a un sistema. | Ocurre cuando un atacante explota vulnerabilidades. | Hackeo de una cuenta. |
| **Seguridad de red** | Protege datos y sistemas en la red. | Usa firewalls, cifrado y control de tráfico. | HTTPS en una web bancaria. |

---

## 🔑 2. Permissions (accesos en sistemas)

### 📌 Definiciones

- **Autenticación**: verificar quién eres  
  → Ej: login con usuario y contraseña  

- **Autorización**: qué puedes hacer  
  → Ej: si puedes borrar usuarios o no  

### ⚖️ Diferencia clave

| Concepto | Qué valida |
|---|---|
| Autenticación | Identidad |
| Autorización | Permisos |

### 💻 Ejemplo developer

- **Login** → proceso de autenticación  
- **Roles (admin/user)** → control de autorización  

### 🌐 Relación con APIs

- API recibe credenciales → autentica  
- API revisa rol → autoriza acceso a endpoint  

---

## 🔒 3. A Good Password

### ✅ ¿Qué hace segura una contraseña?

- Larga (mínimo 12 caracteres)
- Mezcla de letras, números y símbolos
- No usar datos personales

### ❌ ¿Por qué no guardar en texto plano?

- Si la base de datos se filtra → todas las cuentas quedan expuestas

### 🔐 ¿Qué es hashing?

- Es transformar la contraseña en un valor irrevertible  
- Ej: `123456` → `e10adc3949...`

### 💻 Ejemplo developer

- Nunca guardar password directamente  
- Usar hashing (ej: bcrypt)  
- Comparar hashes, no texto  

---

## ⚠️ 4. Vulnerabilities

### 📌 ¿Qué es?

Falla que permite a un atacante hacer algo indebido.

### 🚨 Tipos comunes

- **SQL Injection** → insertar código malicioso  
- **XSS (Cross-Site Scripting)** → scripts en páginas  
- **Exposición de datos** → información sin protección  

### 💥 Ejemplo real

Si no validas input:

```sql
SELECT * FROM users WHERE user = 'admin' OR '1'='1'
```
→ el atacante entra sin contraseña

---

## 🚨 5. Intrusión

### 📌 ¿Qué es?

Acceso no autorizado usando vulnerabilidades.

### 🎯 ¿Qué busca un atacante?

- Datos (usuarios, tarjetas)  
- Control del sistema  
- Interrumpir servicios  

### ⚠️ Consecuencias

- Robo de información  
- Pérdida de confianza  
- Problemas legales  

---

## 🌐 6. Network Security

### 🛡️ ¿Qué protege?

- Datos en tránsito  
- Accesos a sistemas  
- Infraestructura  

### 🔥 ¿Qué es un firewall?

Filtro que decide qué tráfico entra o sale.

### 🔐 ¿Qué es HTTPS?

- HTTP con cifrado (SSL/TLS)  
- Protege la información  

### 💻 Ejemplo developer

Usar HTTPS en APIs evita robo de datos y tokens.

---

## 💻 7. Conexión con desarrollo

### ❌ Errores comunes

- No validar inputs  
- No usar autenticación  
- Exponer endpoints  
- Guardar passwords en texto plano  

### ⚠️ Consecuencias

| Error | Resultado |
|---|---|
| No validar inputs | SQL Injection |
| No proteger rutas | Acceso indebido |
| No usar HTTPS | Datos interceptados |

---

## 🌍 8. Caso práctico

### 🧠 Escenario

> Un usuario accede a información que no le corresponde

### 🔍 ¿Qué falló?

- Permisos mal configurados  
- Falta de validación backend  

### 🧩 Tipo de problema

- Principal: **Autorización (permissions)**  
- También puede ser vulnerabilidad  

### ✅ ¿Cómo evitarlo?

- Validar rol en backend  
- Usar middleware de autorización  
- Controlar accesos por endpoint  

---

## 🧪 9. Analogía

| Concepto | Analogía |
|---|---|
| Permissions | Llaves de distintas puertas en un edificio |
| Password | Llave personal |
| Vulnerabilidad | Puerta sin seguro |
| Intrusión | Ladrón entrando |
| Seguridad de red | Guardia y cámaras del edificio |

---

## 📚 Glosario

| Término | Significado |
|---|---|
| Autenticación | Verificar identidad |
| Autorización | Permitir acciones |
| Hashing | Transformar datos en forma segura |
| API | Comunicación entre aplicaciones |
| Endpoint | Ruta específica de una API |
| Firewall | Filtro de tráfico |
| HTTPS | Comunicación segura |
| SQL Injection | Ataque a base de datos |
| XSS | Inyección de scripts |
| Token | Credencial digital |

---

## 🧠 BONUS

### 🔑 ¿Qué es JWT?

- Token con información del usuario  
- Se usa para autenticación sin sesión  

### 🔐 ¿Qué es autenticación con tokens?

- En vez de sesión → se usa un token  

### 🚦 ¿Qué es rate limiting?

- Limitar requests  
- Evita ataques como fuerza bruta  

---

## 🧾 Conclusión

La seguridad no es opcional en desarrollo: es parte del diseño del sistema.

Conceptos como autenticación, autorización y protección de datos son fundamentales para evitar vulnerabilidades e intrusiones.

Errores simples como no validar inputs o no controlar permisos pueden comprometer toda una aplicación.

> ⚠️ Si tu aplicación funciona pero no es segura, está incompleta.

