# Plataforma Web UNIKA — Gestión de Pagos de Agua Potable

Sistema web cliente-servidor para el control administrativo, cálculo de cuotas fijas, caja de cobro y portal ciudadano del comité de agua potable del **Ejido El Lobo** (Delegación Álvaro Obregón, Ciudad Valles, S.L.P.).

---

## Alcance del Proyecto

* **Padrón objetivo:** 120 cuentas domiciliarias (~600 habitantes).
* **Esquema de cobro:** Tarifa comunitaria fija de **$50.00 MXN/mes** (sin medidores volumétricos).
* **Roles de usuario:** Administrador / Comité (gestión de padrón, caja y reportes) y Ciudadano (consulta de estado de cuenta y recibos PDF).
* **Cronograma de ejecución:**
  * **Etapa 1 — Documentación, Análisis y Diseño (2026):** 31/08/2026 al 09/10/2026 *(Completada)*.
  * **Etapa 2 — Desarrollo (4 Sprints), Pruebas QA y Entrega (2027):** 01/02/2027 al 14/05/2027 *(Programada)*.

## Stack Tecnológico

* **Backend:** PHP 8.x con sentencias preparadas **PDO** y cifrado `password_hash` (`bcrypt`).
* **Base de datos:** MySQL relacional (3FN).
* **Frontend:** HTML5, CSS3, JavaScript y **Bootstrap 5** (diseño responsivo).
* **Entorno y despliegue:** XAMPP (local/QA), Git/GitHub y dominio `unika.com.mx` con SSL.

## Estrategia de Ramas (Git Flow Simplificado)

* `main`: Rama protegida de producción (solo recibe cambios validados mediante Pull Request).
* `develop`: Rama principal de integración para pruebas QA durante los 4 Sprints.
* `feature/<modulo>`: Ramas de trabajo por módulo (`feature/sprint1-seguridad`, `feature/sprint2-adeudos`, `feature/sprint3-caja`, `feature/sprint4-recibos`).

## Estructura Planificada del Repositorio

```text
unika-ejido-el-lobo/
├── database/          # Scripts SQL (esquema 3FN y carga depurada)
├── public/            # Activos estáticos (CSS, JS, imágenes Bootstrap 5)
├── src/               # Lógica backend PHP (PDO, autenticación, caja, PDF)
├── docs/              # Documentación técnica, UML y plan de pruebas UAT
└── README.md
