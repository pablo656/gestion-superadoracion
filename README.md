# SuperAdoración

Aplicación web de gestión para un supermercado. Los clientes consultan el catálogo, reservan productos y encargan comidas preparadas; el personal gestiona el stock, las reservas, los pedidos y los usuarios desde un panel de administración.

Proyecto realizado en pareja con Alejandro García.

## Funcionalidades

**Clientes**

- Registro con verificación por correo electrónico.
- Catálogo de productos con búsqueda, categorías, subcategorías, stock y descuentos.
- Reserva de productos y seguimiento de las reservas desde el perfil.
- Pedidos de comidas con fecha de entrega y mensaje para el supermercado.

**Administración**

- Alta, edición y baja de productos y comidas, con subida de imágenes.
- Selección de los productos que aparecen en la página de inicio.
- Gestión de reservas y pedidos (pendientes y realizados).
- Gestión de usuarios y roles: cliente, administrador y dueño.

## Tecnología

- PHP con arquitectura MVC propia, sin frameworks.
- MySQL (mysqli, consultas preparadas) con claves foráneas y triggers que ajustan el stock al crear, modificar o cancelar reservas.
- JavaScript para la validación de formularios en el cliente.
- Envío de correo transaccional con la API de Brevo.
- URLs limpias con `mod_rewrite` (`/catalogo`, `/pedidos`, `/administrador/productos`...).

## Seguridad

- Contraseñas almacenadas con `password_hash()` (bcrypt).
- Bloqueo temporal de la cuenta tras 5 intentos de inicio de sesión fallidos.
- Tokens CSRF en el panel de administración.
- Tokens de verificación de correo con fecha de caducidad.
- Acceso al panel de administración restringido a los roles de administrador y dueño.

## Estructura

```text
mvc/
├── bd/           Conexión a la base de datos y script SQL (codigo_sql/supermercado.sql)
├── config/       Configuración del correo y URL base
├── controller/   Controladores de usuarios, productos, comidas, reservas y pedidos
├── helpers/      Envío de correo (Mailer)
├── model/        Acceso a datos
└── vista/        Páginas de cliente y de administración, CSS y JavaScript
diseño/           Documentación del proyecto
```

## Instalación en local

Requisitos: XAMPP (Apache con `mod_rewrite`, PHP y MySQL).

1. Clonar el repositorio dentro de `htdocs`.
2. Crear la base de datos importando `mvc/bd/codigo_sql/supermercado.sql` desde phpMyAdmin.
3. Revisar los datos de conexión en `mvc/bd/bd.php` (por defecto `root` sin contraseña).
4. Configurar el correo en `mvc/config/mail_config.php`: clave de API de Brevo, remitente y `APP_URL`.
5. Abrir `http://localhost/<carpeta>/mvc/vista/IndexHome.php`.

Sin clave de Brevo la aplicación funciona, pero no se envían los correos de verificación.
