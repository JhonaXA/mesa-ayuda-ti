# Nexo TI — Sistema de Mesa de Ayuda (Help Desk)

Sistema de gestión de incidencias informáticas orientado a centralizar solicitudes de soporte, organizar su atención y consultar el estado de cada intervención. El proyecto está diseñado para áreas de tecnología, laboratorios de cómputo y mesas de ayuda.

**Alcance de este repositorio:** demostración interactiva del frontend. La implementación integral con PHP y MySQL se preparó por separado; no está alojada en GitHub Pages y queda pendiente su validación de integración.

## Funcionalidades

- Registro, consulta, edición y eliminación de incidencias (CRUD), según el perfil.
- Autenticación y diferenciación de roles: técnico y solicitante.
- Gestión de prioridades, asignación de responsables y seguimiento de estados.
- Búsqueda de tickets y filtrado por prioridad y estado.
- Panel de indicadores y exportación de información a CSV.
- Interfaz responsiva.

## Stack tecnológico

| Capa | Versión integral | Demo web |
|---|---|---|
| Frontend | HTML5, CSS3 y JavaScript | HTML5, CSS3 y JavaScript |
| Backend | PHP 8.1+ y API JSON | Simulación en JavaScript |
| Datos | MySQL/MariaDB mediante PDO | Datos sintéticos y LocalStorage |
| Arquitectura | Separación modelo, controlador y vista (MVC) | Cliente web estático |

## Arquitectura de la versión integral

```mermaid
flowchart LR
    A[Interfaz web] --> B[Controlador PHP / API JSON]
    B --> C[Modelos de usuario y tickets]
    C --> D[(MySQL)]
```

El backend preparado contempla sesiones PHP, contraseñas con hash, validación de entradas, permisos según rol, protección CSRF y consultas preparadas mediante PDO. La base de datos contempla las entidades usuarios e incidencias y sus relaciones.

## Probar la demostración

Abre `index.html` en tu navegador. Para el inicio de sesión simulado puedes utilizar:

| Rol | Usuario | Contraseña de prueba |
|---|---|---|
| Técnico | tecnico@demo.test | Demo1234! |
| Solicitante | usuario@demo.test | Demo1234! |

La vista de técnico permite administrar tickets; el solicitante consulta y registra sus propias incidencias. Los datos y credenciales son ficticios.

## Despliegue y estado

La demo puede publicarse en GitHub Pages. La versión integral requiere PHP 8.1+, PDO MySQL y un servidor compatible, como XAMPP. Su código backend y esquema SQL se encuentran en la distribución independiente del proyecto; deben validarse en un entorno local antes de un despliegue real.

En GitHub Pages las operaciones se simulan y se guardan localmente en el navegador. No se utiliza un servicio de autenticación real ni una base de datos remota. No introducir datos reales.

## Competencias aplicadas

Desarrollo web, programación JavaScript, modelado relacional, diseño de API JSON, CRUD, arquitectura MVC, soporte TI y gestión de incidencias.
