# ¡Bienvenid@ a mi perfil de GitHub!

**Hola, soy Gema Rodríguez**

**Desarrolladora Full Stack Junior**

He finalizado el Grado Superior de Desarrollo de Aplicaciones Web y actualmente continúo mi formación en el Grado en Ingeniería Informática, orientando mi perfil profesional hacia el desarrollo Full Stack Junior.

Vengo de una trayectoria de 18 años en el entorno bancario, donde he trabajado en soporte técnico y funcional, resolución de incidencias, gestión responsable de información sensible y apoyo al equipo. Esta experiencia me aporta una visión práctica, analítica y orientada a soluciones.

Actualmente desarrollo proyectos web combinando frontend, backend, APIs REST, bases de datos y e-commerce, con foco en crear soluciones funcionales, responsive y orientadas a usuario.

Aquí encontrarás proyectos académicos y personales donde aplico:

* desarrollo ***frontend moderno***
* ***backend conectado a base de datos***
* ***APIs REST***
* ***arquitectura cliente-servidor***
* ***programación orientada a objetos***
* ***lógica de negocio aplicada***
* ***proyectos orientados a banca, datos e inteligencia artificial***

---

## 🎯 Objetivo

Seguir desarrollándome como desarrolladora Full-Stack, aplicando los conocimientos adquiridos en Desarrollo de Aplicaciones Web (DAW) y ampliando mi formación con el Grado en Ingeniería Informática.

Actualmente estoy enfocando mi evolución profesional hacia proyectos con **backend, APIs REST, datos, automatización e inteligencia artificial aplicada**, combinando mi experiencia previa en banca digital con el desarrollo de soluciones web completas.

---

## 💡 Mi filosofía

A problemas, soluciones. Cada proyecto nace como una oportunidad para aprender, aplicar conocimientos y construir soluciones útiles, eficientes y escalables.

Creo en la mejora continua, el aprendizaje constante y el desarrollo práctico como motor de crecimiento profesional.

---

## 🧭 Mi enfoque

Me gusta entender los proyectos de forma global. Mi experiencia combinando desarrollo web, soporte funcional, trabajo en equipo y conocimiento de negocio me permite aportar una visión 360º, conectando la parte técnica con el flujo de datos, la experiencia de usuario y las necesidades reales del producto o negocio.

---

## 👩‍💻 Perfil técnico

* Desarrollo de ***aplicaciones web completas (Frontend + Backend)***
* Implementación de ***APIs REST***
* Backend con ***Django y Django REST Framework***
* Conexión y gestión de ***bases de datos relacionales***
* Autenticación, permisos y protección de endpoints
* ***Programación Orientada a Objetos***
* Manejo de ***ficheros y control de excepciones***
* Evolución de ***proyectos académicos hacia estructuras profesionales***
* Desarrollo de proyectos orientados a ***banca digital, datos e inteligencia artificial aplicada***

---

## ⭐ Proyecto destacado principal

# 🏦 SmartBank AI — Aplicación bancaria Full-Stack con Django, Next.js e IA

**SmartBank AI** es una aplicación bancaria Full-Stack en desarrollo, construida con **Python, Django REST Framework, Next.js, TypeScript y Tailwind CSS**.

El proyecto simula una banca digital moderna con gestión de usuarios, cuentas, movimientos, transferencias, autenticación por token, operaciones bancarias reales desde frontend, área personal editable, conversor de divisas conectado a una API externa en tiempo real, contratación de productos bancarios y chatbot financiero conectado al backend.

SmartBank AI nace como evolución de mis proyectos financieros anteriores, con el objetivo de construir una aplicación más completa, profesional y escalable, aplicando lógica real de backend, seguridad, control de permisos, relaciones entre modelos, trazabilidad de operaciones, consumo de APIs externas y una interfaz frontend conectada a datos reales.

Este proyecto conecta directamente con mi experiencia previa en banca digital, donde he trabajado durante años en soporte técnico y funcional, resolución de incidencias, gestión de información sensible y acompañamiento a usuarios.

Actualmente el proyecto se encuentra en desarrollo activo y ya cuenta con una base completa Full-Stack: backend en Django REST Framework, frontend en Next.js, autenticación por token, operaciones bancarias reales, solicitudes de productos bancarios y un primer chatbot financiero conectado a Django.

La próxima evolución será mejorar el asistente inteligente para que pueda guiar al usuario por las diferentes secciones del panel, ejecutar consultas seleccionadas y ofrecer recomendaciones financieras más personalizadas.

---

## Estado actual de SmartBank AI

Actualmente el proyecto ya cuenta con:

### Backend

- Proyecto Django configurado.
- Estructura modular por aplicaciones.
- Modelo de usuario personalizado con acceso mediante DNI.
- Panel de administración de Django.
- Modelos de usuarios, cuentas, movimientos y transferencias.
- Modelo de solicitudes de productos bancarios.
- API REST con Django REST Framework.
- Serializers, ViewSets, routers y endpoints organizados.
- Filtros, búsquedas y ordenación.
- Permisos por usuario autenticado.
- Autenticación mediante token.
- Registro de clientes desde API.
- Creación automática de cuenta corriente inicial al registrar un cliente.
- Consulta del usuario autenticado.
- Edición de datos personales mediante `PATCH`.
- Operaciones bancarias desde API:
  - Ingreso.
  - Gasto.
  - Transferencia.
- Actualización automática de saldos.
- Creación automática de movimientos asociados.
- Validaciones de saldo, cuenta activa y permisos.
- Uso de transacciones con `transaction.atomic` para operaciones críticas.
- Backend de contratación de productos bancarios:
  - Préstamo online.
  - Tarjeta.
  - Cuenta adicional.
  - Cuenta de ahorro.
  - Cuenta menor de edad.
- Solicitudes de productos protegidas por usuario.
- Estado inicial automático de solicitudes como `pendiente`.
- Validaciones específicas según el producto solicitado.
- Endpoint propio para asistente financiero.
- Documentación de API con Swagger/OpenAPI.

### Frontend

- Frontend desarrollado con Next.js, TypeScript y Tailwind CSS.
- Pantalla de acceso conectada con el backend.
- Pantalla de registro conectada con el backend.
- Panel financiero visual e interactivo.
- Navegación por secciones:
  - Resumen.
  - Movimientos.
  - Operaciones.
  - Cambio Divisa.
  - Menú.
- Selección de cuentas.
- Historial de movimientos filtrado por cuenta.
- Operaciones reales desde frontend:
  - Ingresos.
  - Gastos.
  - Transferencias.
- Transferencias con selección de cuenta destino mediante desplegable.
- Área personal editable.
- Menú de contratación conectado al backend:
  - Préstamo online.
  - Tarjeta asociada a una cuenta.
  - Cuenta adicional.
  - Cuenta de ahorro.
  - Cuenta menor de edad.
- Formularios dinámicos según el producto seleccionado.
- Sección de seguimiento de solicitudes:
  - Mis solicitudes.
  - Estado de la solicitud.
  - Cuenta asociada.
  - Importe y plazo cuando corresponde.
- Visualización de productos o solicitudes asociadas a una cuenta desde el resumen.
- Conversor de divisas conectado a una API externa en tiempo real.
- Chatbot financiero flotante conectado a Django.
- Servicio centralizado de rutas API en `src/servicios/api.ts`.

---

## Funcionalidades principales desarrolladas

- Registro de usuarios con DNI y contraseña.
- Login y logout mediante token.
- Consulta del usuario autenticado.
- Actualización de datos personales desde el área privada.
- Gestión de cuentas bancarias.
- Gestión de movimientos.
- Gestión de transferencias.
- Restricción de datos según el usuario conectado.
- Operaciones bancarias protegidas.
- Panel financiero conectado a datos reales.
- Conversor de divisas con API externa.
- Contratación de productos bancarios desde el frontend.
- Registro de solicitudes en Django REST Framework.
- Visualización de solicitudes del usuario autenticado.
- Asociación de tarjetas y productos a cuentas concretas.
- Chatbot financiero con consultas sobre saldo, ingresos, gastos y recomendaciones de ahorro.
- Panel de administración para supervisar usuarios, cuentas, movimientos, transferencias, tokens y solicitudes de productos.

---

## Endpoints principales

```text
/api/usuarios/
/api/cuentas/
/api/movimientos/
/api/transferencias/
/api/operaciones/ingreso/
/api/operaciones/gasto/
/api/operaciones/transferencia/
/api/auth/registro/
/api/auth/login/
/api/auth/logout/
/api/auth/me/
/api/asistente/consulta/
/api/solicitudes-productos/
/api/docs/
```

---

## Tecnologías utilizadas en SmartBank AI

- Python.
- Django.
- Django REST Framework.
- Next.js.
- React.
- TypeScript.
- Tailwind CSS.
- SQLite en desarrollo.
- Token Authentication.
- Swagger/OpenAPI.
- API REST.
- Consumo de API externa para cambio de divisas.
- Git y GitHub.

---

## Próximas mejoras previstas

- Despliegue completo del frontend y backend.
- Migración de base de datos de desarrollo a PostgreSQL para producción.
- Mejora del chatbot financiero para que pueda guiar al usuario por las diferentes secciones del panel.
- Incorporación de más consultas inteligentes sobre saldo, ingresos, gastos, movimientos y productos contratados.
- Recomendaciones financieras más personalizadas.
- Creación de modelos específicos para tarjetas activas, retenciones y productos aprobados.
- Mejora de pruebas, seguridad y preparación para producción.

---

## Enlaces

📂 **Repositorio principal del portafolio**  
https://github.com/GemaRJ/Portafolio-Proyectos-Fullstack

📂 **Código de SmartBank AI**  
https://github.com/GemaRJ/Portafolio-Proyectos-Fullstack/tree/main/smartbank-ai

---

## 🏦 Proyecto financiero destacado anterior

### 360° Personal & Financial Manager

Aplicación web de **gestión financiera personal con lógica bancaria real**.

🌐 **Demo en vivo**  
https://react-eta-red.vercel.app/

### 🔐 Credenciales de prueba

| Campo | Valor |
|------|------|
| DNI | 12345678X |
| Contraseña | 1234 |

## 📸 Galería del Proyecto

**[Ver fotos del sistema](https://github.com/GemaRJ/React/tree/main/Im%C3%A1genes%20Demo%20Banco)**

--- 

📂 **Repositorio**  
https://github.com/GemaRJ/React/tree/main/banco

### Tecnologías

React + TypeScript  
Bootstrap  
Supabase  
SweetAlert2  
Deploy en Vercel  

### Funcionalidades

- gestión de cuentas bancarias  
- control de ingresos y gastos  
- transferencias entre cuentas  
- retenciones de tarjeta pendientes  
- conversor multidivisa **EUR / USD / GBP con API REST**  
- precisión financiera a **dos decimales**

Este proyecto aplica **lógica contable real trasladada a una aplicación web moderna**.

---

## 💼 Portafolio Full-Stack

⭐ **Repositorio principal**

https://github.com/GemaRJ/Portafolio-Proyectos-Fullstack

Repositorio dedicado a proyectos con **arquitectura profesional simulando entornos reales de desarrollo**.

Incluye aplicaciones desarrolladas con:

- Python + Django
- Django REST Framework
- Angular + TypeScript
- React + TypeScript
- Next.js
- PHP + MySQL
- Node.js + Express
- Supabase
- Autenticación
- APIs REST
- CRUD completos
- Separación **Frontend / Backend**
- Estructura basada en **Modelo – Vista – Controlador (MVC)**

Este repositorio representa mi evolución hacia un **perfil Junior Full-Stack con enfoque profesional**, incorporando proyectos cada vez más completos, con lógica de negocio, bases de datos, APIs, autenticación y futura integración con inteligencia artificial.

---

## 🌟 Proyectos aplicados

# 🏠 Sistema de Gestión Inmobiliaria (MVC)

Este proyecto es una plataforma de gestión inmobiliaria desarrollada en **PHP y MySQL**, estructurada bajo el patrón **Modelo-Vista-Controlador (MVC)**. Permite la administración integral de propiedades y usuarios mediante un sistema de permisos basado en roles.

---

## 📸 Galería del Proyecto

**[Ver fotos del sistema](https://github.com/GemaRJ/PHP/tree/main/PROYECTOS%20PERSONALES/Im%C3%A1genes%20Demo%20Inmobiliria)**

---

## 🔐 Credenciales de Acceso (Demo)

Para probar las diferentes funcionalidades y la gestión de permisos según el rol, puedes utilizar los siguientes usuarios:

| Perfil | Email | Contraseña | Rol |
| :--- | :--- | :--- | :--- |
| **GEMA** | ADMIN@GEMA.COM | 1234 | Administrador |
| **ENZO** | ENZO@ENZO.COM | 1234  | Vendedor |
| **CARLOS** | CARLOS@CARLOS.COM | 1234  | Comprador |

---

# 💎 Tienda de Joyas - Luxury E-commerce Design

Este proyecto es una propuesta de diseño para una tienda de joyería de alta gama, centrada en ofrecer una experiencia de usuario (UX) elegante y una interfaz (UI) visualmente impactante. Se ha puesto especial énfasis en la arquitectura de la información y en la adaptabilidad del catálogo.

---

## 📸 Galería del Proyecto

**[Ver capturas del diseño responsivo](https://github.com/GemaRJ/Diseno_Interfaces/tree/main/PROYECTO%20PERSONALES/Tienda_Joyas_Bootstrap/Im%C3%A1genes%20Demo%20Joyas)**

---

### 🛍️ Angular Shop – SPA E-commerce  
**Angular + TypeScript + API REST**

Aplicación SPA completa que simula una tienda online, desarrollada con Angular siguiendo arquitectura moderna basada en componentes y servicios.

🌐 **Demo en producción**  
👉 https://angular-one-tau-51.vercel.app/productos  

📂 **Repositorio**  
👉 https://github.com/GemaRJ/Angular/tree/main/tienda  

---

### 🚀 Funcionalidades principales

- catálogo de productos dinámico desde API externa  
- filtros en tiempo real (categoría, marca, precio)  
- detalle de producto desplegable  
- carrito de compra con estado compartido  
- cálculo automático de totales  
- formulario de contacto con validación  
- historial persistente mediante localStorage  
- navegación SPA sin recargas  
- diseño responsive  

---

### 🧠 Conceptos aplicados

- arquitectura basada en componentes  
- servicios para gestión de estado  
- comunicación entre componentes  
- consumo de APIs REST  
- formularios y validación  
- persistencia en cliente  
- despliegue en producción con Vercel  

---

💡 Este proyecto representa la transición de ejercicios académicos a una aplicación frontend completa, simulando un entorno real de desarrollo.

---

### 🛒 Tienda Online con Carrito  
**JavaScript + API**

Aplicación con:

- lógica de carrito  
- consumo de API  
- manipulación dinámica del DOM  

🔗 https://github.com/GemaRJ/JavaScript/tree/main/PROYECTOS%20PERSONALES/Tienda_productos_carrito

---

### 🎮 Mini Juegos en JavaScript

Incluye:

- Tres en raya  
- Trivial  
- Veintiuna  
- Juegos educativos  

🔗 https://github.com/GemaRJ/JavaScript/tree/main/PROYECTOS%20PERSONALES/Minijuegos

---

### ☕ Sistema Cafetería / Inventario  
**Python – Programación Orientada a Objetos**

Gestión de productos aplicando:

- clases  
- persistencia en ficheros  
- control estructurado  

🔗 https://github.com/GemaRJ/Python/tree/main/PROYECTOS%20PERSONALES/Cafeter%C3%ADa

---

### 🎲 Biblioteca, Bingo y Carrera de Coches  
**Java**

Aplicación de conceptos:

- programación orientada a objetos  
- excepciones  
- manejo de ficheros  

🔗 https://github.com/GemaRJ/JAVA/tree/main/Proyecto%20Personales

---

### 🧮 Gestor de Tareas y Proyectos  
**C# / .NET**

Aplicación de gestión basada en:

- programación orientada a objetos  
- control estructurado  
- lógica de gestión de proyectos  

🔗 https://github.com/GemaRJ/Fundamentos-de-Programacion-Csharp/tree/main/Proyectos%20Personales/Gestor%20de%20Tareas

---

### 🛠️ Pila tecnológica

***🏗️ Arquitectura y APIs***

- Aplicación de arquitectura MVC en proyectos web.
- Desarrollo de funcionalidades CRUD.
- Diseño e implementación de APIs REST.
- Desarrollo backend con Django REST Framework.
- Consumo e integración de APIs externas.
- Separación entre frontend, backend y capa de datos.
- Gestión de formularios, validaciones y lógica de negocio.
- Autenticación, permisos y protección de rutas/endpoints.
- Trabajo con datos estructurados en formato JSON.
- Uso de transacciones para operaciones críticas.

***💻 Lenguajes de programación***

Frontend & Scripting: JavaScript (ES6+), TypeScript.

Backend: Python, PHP.

Conocimientos adicionales: Java, C#.

***🚀 Frameworks y Entornos***

Frontend: React, Angular, Vue, Next.js.

Backend: Django, Django REST Framework, Node.js, Express.

CMS & e-commerce: WordPress, WooCommerce, Shopify, Liquid.

Estilos: HTML5, CSS3, Bootstrap, Tailwind, diseño responsive.

## 📊 Bases de Datos y Herramientas

- Bases de datos: MySQL, SQLite, Supabase.
- Herramientas de gestión: phpMyAdmin, DBeaver.
- Control de versiones y despliegue: Git, GitHub, Vercel.
- Análisis y visualización de datos: Power BI, Looker Studio.

---

## 📂 Repositorios por tecnología

🔹 Despliegues Vercel  
https://github.com/GemaRJ/Despliegues-VERCEL

🔹 Lenguaje de Marcas  
https://github.com/GemaRJ/Lenguaje-de-Marcas

🔹 Fundamentos de Programación C#  
https://github.com/GemaRJ/Fundamentos-de-Programacion-Csharp

🔹 JAVA  
https://github.com/GemaRJ/JAVA

🔹 JavaScript  
https://github.com/GemaRJ/JavaScript

🔹 Angular  
https://github.com/GemaRJ/Angular

🔹 React  
https://github.com/GemaRJ/React

🔹 Vue  
https://github.com/GemaRJ/Vue

🔹 PHP  
https://github.com/GemaRJ/PHP

🔹 Python  
https://github.com/GemaRJ/Python

🔹 Portafolio Full-Stack  
https://github.com/GemaRJ/Portafolio-Proyectos-Fullstack

---

## 📜 Certificaciones académicas

🎖️ ***Agile y Scrum — Avanzado***

🎖️ ***Inteligencia Artificial — Intermedio***

🎖️ ***Gestión de Portafolio de Proyectos — Avanzado***

🎖️ ***Power BI — Santander Open Academy***

🎖️ ***Desarrollo con IA: Programa con Agentes — BIG School***

Certificaciones obtenidas dentro de mi formación académica.

🔗 Todas pueden consultarse en LinkedIn.

---

## 📬 Contacto

📧 ***[gema.rj87@gmail.com](mailto:gema.rj87@gmail.com)***

💼 LinkedIn  
https://www.linkedin.com/in/gema-rj/

🐙 GitHub  
https://github.com/GemaRJ

---

✨ Este perfil refleja mi evolución técnica, **mi experiencia profesional en entornos críticos y mi transición hacia un perfil Full Stack Junior con visión práctica, funcional y orientada a negocio**.

Actualmente sigo construyendo proyectos propios para reforzar mi perfil técnico, especialmente en **backend, APIs REST, datos e inteligencia artificial aplicada**.
