<p align="center">
  <img src="rag.png" alt="RentAndGo - Plataforma de Reservas de Alojamientos" width="100%" />
</p>

<h1 align="center">🏠 Rent and Go</h1>

<p align="center">
  <strong>Plataforma Web de Reservas de Alojamientos Vacacionales</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/PHP-8.0+-777BB4?style=for-the-badge&logo=php&logoColor=white" alt="PHP" />
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5" />
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3" />
  <img src="https://img.shields.io/badge/Apache-D22128?style=for-the-badge&logo=apache&logoColor=white" alt="Apache" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Estado-En%20Producción-brightgreen?style=flat-square" alt="Estado" />
  <img src="https://img.shields.io/badge/Versión-1.0-blue?style=flat-square" alt="Versión" />
  <img src="https://img.shields.io/badge/Licencia-Privada-red?style=flat-square" alt="Licencia" />
</p>

---

## ⚠️ Aviso sobre el Código Fuente

> **Este repositorio es únicamente informativo.** El código fuente de RentAndGo no se encuentra disponible públicamente debido a un **acuerdo de confidencialidad y derechos de propiedad intelectual** con el cliente. Este README tiene como objetivo documentar las características del proyecto, las tecnologías utilizadas y la arquitectura implementada con fines de portafolio profesional.

---

## 📖 Descripción

**Rent and Go** es una plataforma web completa de gestión y reservas de alojamientos vacacionales inspirada en la experiencia de usuario de plataformas como Booking.com. Permite a los propietarios publicar sus propiedades (casas, departamentos, casas quintas) y a los usuarios buscar, comparar y reservar alojamientos de forma intuitiva.

El sistema fue desarrollado como una solución integral que abarca desde la búsqueda y filtrado de propiedades hasta la gestión de reservas, pagos, notificaciones por email y un panel de administración completo con roles y permisos.

---

## ✨ Funcionalidades Principales

### 🔍 Para Usuarios

- **Buscador avanzado** con filtros por tipo de alojamiento, ubicación, fechas y cantidad de personas
- **Galería de imágenes** estilo carrusel con soporte de video embebido
- **Sistema de reservas** con cálculo dinámico de precios, descuentos y recargos
- **Calendario interactivo** con visualización de disponibilidad en tiempo real
- **Comprobantes de pago** con carga y seguimiento del estado
- **Historial de reservas** personal con detalle de cada operación
- **Notificaciones por email** en cada etapa del proceso de reserva

### 🛠️ Para Propietarios

- **Publicación de propiedades** con formulario completo (imágenes, amenidades, precios, ubicación)
- **Gestión de disponibilidad** con bloqueo manual de fechas
- **Sincronización iCal** para importar/exportar calendarios con otras plataformas (Airbnb, Booking, etc.)
- **Panel de gestión** de reservas recibidas

### 👑 Para Administradores

- **Panel de control completo** con estadísticas del sistema
- **Gestión de usuarios** con sistema de roles y permisos granulares
- **Aprobación de propiedades** antes de su publicación
- **Configuración de descuentos y recargos** por temporada
- **Registro y monitoreo de emails** enviados
- **Configuración SMTP** desde el panel de administración

---

## 🛠️ Stack Tecnológico

### Frontend

| Tecnología               | Uso                                                                         |
| ------------------------ | --------------------------------------------------------------------------- |
| **HTML5**                | Estructura semántica del sitio                                              |
| **CSS3**                 | Estilos modernos con CSS Variables, glassmorphism, gradientes y animaciones |
| **JavaScript (Vanilla)** | Toda la lógica del cliente sin dependencias de frameworks                   |
| **Font Awesome 6**       | Sistema de iconografía                                                      |
| **Flatpickr**            | Selector de fechas interactivo con visualización multi-mes                  |
| **MADE Tommy Soft**      | Tipografía principal para headings y elementos destacados                   |
| **Nunito Sans**          | Tipografía secundaria para cuerpo de texto                                  |

### Backend

| Tecnología          | Uso                                                    |
| ------------------- | ------------------------------------------------------ |
| **PHP 8.0+**        | Lógica del servidor y API RESTful                      |
| **MySQL / MariaDB** | Base de datos relacional                               |
| **Apache**          | Servidor web con mod_rewrite                           |
| **PHPMailer**       | Envío de emails transaccionales vía SMTP               |
| **iCal Parser**     | Sincronización de calendarios con plataformas externas |

### Infraestructura

| Tecnología     | Uso                                         |
| -------------- | ------------------------------------------- |
| **XAMPP**      | Entorno de desarrollo local                 |
| **cPanel**     | Gestión del hosting en producción           |
| **Gmail SMTP** | Servicio de envío de emails transaccionales |
| **Git**        | Control de versiones                        |

---

## 🏗️ Arquitectura

El proyecto sigue una arquitectura **MVC (Modelo-Vista-Controlador)** con separación clara entre frontend y backend:

```
rentandgo/
├── 🎨 frontend/
│   ├── index.html                # Página principal con buscador
│   ├── property.html             # Detalle de propiedad con galería
│   ├── reservation.html          # Flujo de reserva
│   ├── payment.html              # Carga de comprobante de pago
│   ├── my_bookings.html          # Historial de reservas del usuario
│   ├── login.html / register.html
│   ├── admin.html                # Panel de administración completo
│   ├── about.html / privacy.html / terms.html
│   └── assets/
│       ├── css/style.css         # Estilos centralizados
│       ├── js/main.js            # Lógica principal del cliente
│       └── uploads/              # Imágenes subidas por usuarios
│
├── ⚙️ backend/
│   ├── api/                      # 50+ endpoints RESTful
│   │   ├── get_properties.php
│   │   ├── get_property_detail.php
│   │   ├── create_reservation.php
│   │   ├── login.php / register.php
│   │   ├── export_calendar.php / import_calendar.php
│   │   ├── admin_*.php           # Endpoints administrativos
│   │   └── ...
│   ├── config/                   # Configuración de DB y email
│   ├── models/                   # Modelos de datos
│   │   ├── Property.php
│   │   ├── Booking.php
│   │   └── User.php
│   ├── migrations/               # Migraciones de base de datos
│   ├── utils/                    # Utilidades compartidas
│   └── cron/                     # Tareas programadas
│
└── 📁 img/                       # Recursos gráficos del sistema
```

---

## 🔒 Seguridad

El sistema implementa múltiples capas de seguridad:

- 🔐 **Contraseñas hasheadas** con `password_hash()` de PHP (bcrypt)
- 🛡️ **Prepared Statements** para prevención de SQL Injection
- 🧹 **Sanitización de datos** en cliente y servidor
- 🚫 **Protección XSS** con escape de output
- 🔑 **Sistema de roles y permisos** granular
- 🍪 **Sesiones seguras** con flags httpOnly y secure
- 🌐 **CORS configurado** para peticiones controladas
- ✅ **Validación dual** (client-side + server-side)

---

## 🎨 Diseño y UX

### Paleta de Colores

| Color         | Hex       | Uso                                  |
| ------------- | --------- | ------------------------------------ |
| 🟢 Primary    | `#33a9ac` | Marca principal, botones, navegación |
| 🟠 Secondary  | `#ffa646` | Acentos, CTAs, precios destacados    |
| ⚫ Dark       | `#262626` | Textos principales                   |
| ⚪ Background | `#D5D5D5` | Fondo general                        |

### Características de Diseño

- **Responsive Design** adaptado a todos los dispositivos
- **Carrusel de imágenes** personalizado con navegación por teclado y thumbnails
- **Glassmorphism** en elementos de interfaz
- **Micro-animaciones** para mejorar la experiencia de usuario
- **Toast notifications** para feedback en tiempo real
- **Cards con sombras** sutiles y transiciones hover

---

## 📡 API RESTful

El backend expone una API RESTful completa con más de **50 endpoints**:

| Método | Endpoint                         | Descripción                        |
| ------ | -------------------------------- | ---------------------------------- |
| `GET`  | `/api/get_properties.php`        | Listado de propiedades con filtros |
| `GET`  | `/api/get_property_detail.php`   | Detalle completo de una propiedad  |
| `GET`  | `/api/get_occupied_dates.php`    | Fechas ocupadas de una propiedad   |
| `POST` | `/api/login.php`                 | Autenticación de usuarios          |
| `POST` | `/api/register.php`              | Registro de nuevos usuarios        |
| `POST` | `/api/create_reservation.php`    | Creación de reservas               |
| `POST` | `/api/submit_payment_proof.php`  | Carga de comprobante de pago       |
| `GET`  | `/api/export_calendar.php`       | Exportación iCal                   |
| `POST` | `/api/import_calendar.php`       | Importación iCal                   |
| `POST` | `/api/admin_create_property.php` | Crear propiedad (admin)            |
| `GET`  | `/api/admin_get_statistics.php`  | Estadísticas del sistema           |
| `POST` | `/api/admin_confirm_booking.php` | Confirmar reserva (admin)          |
|        | ...                              | Y más de 40 endpoints adicionales  |

---

## 📊 Características Técnicas Destacadas

- **API RESTful** con respuestas JSON estandarizadas
- **Arquitectura MVC** en el backend
- **Separación de concerns** clara entre HTML, CSS y JS
- **CSS Variables** para sistema de theming consistente
- **Lazy loading** de imágenes y recursos
- **Sistema de migraciones** para evolución de la base de datos
- **Cron jobs** para tareas automatizadas
- **Sincronización iCal** bidireccional con plataformas externas
- **Sistema de emails transaccionales** con registro y monitoreo
- **Queries optimizadas** con índices y prepared statements

---

## 👨‍💻 Rol en el Proyecto

Participé como **desarrollador full-stack**, encargándome de:

- Diseño e implementación de la interfaz de usuario completa
- Desarrollo de la API RESTful y lógica de negocio
- Modelado y gestión de la base de datos
- Implementación del sistema de autenticación y roles
- Integración del sistema de emails transaccionales
- Sincronización con calendarios externos (iCal)
- Optimización de rendimiento y seguridad
- Despliegue a producción

---

<p align="center">
  <sub>🔒 Código fuente privado por acuerdo de confidencialidad con el cliente</sub>
</p>

<p align="center">
  <sub>Desarrollado con ❤️ | 2026</sub>
</p>
