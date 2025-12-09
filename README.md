# Pagina web

![Estado del Proyecto](https://img.shields.io/badge/Estado-En_Desarrollo-yellow) ![Versión](https://img.shields.io/badge/Versión-1.0.0-blue)

## 📖 Descripción
Pagina web caso de estudio.

## 🛠️ Tecnologías Utilizadas
* **Frontend:** [Ej: HTML5, CSS3, React, Vue.js]
* **Backend:** [Ej: Node.js, Python/Django, PHP]
* **Base de Datos:** [Ej: MySQL, MongoDB]
* **Control de Versiones:** Git & GitHub/GitLab

---

## 🔀 Control de Versiones y Estrategia de Ramas (Git Workflow)

Este proyecto sigue una metodología de trabajo estricta para asegurar la integridad del código en producción y facilitar la colaboración.

### Estrategia de Ramificación
Utilizamos un modelo basado en **Feature Branching** (Ramas por funcionalidad).

1.  **`main` / `master`**:
    * Contiene el código de **producción**.
    * Todo el código aquí es estable y funcional.
    * *Nunca* se hace commit directamente sobre esta rama.

2.  **`develop`** (Opcional, para proyectos grandes):
    * Rama de integración principal. Aquí se unen todas las nuevas funcionalidades antes de pasar a producción.

3.  **`feature/nombre-funcionalidad`**:
    * Ramas temporales creadas para desarrollar nuevas características.
    * Se crean a partir de `main` (o `develop`).
    * Ejemplo: `feature/login-usuario`, `feature/carrito-compras`.

4.  **`bugfix/nombre-error`** o **`hotfix/`**:
    * Ramas destinadas a corregir errores específicos.

### Flujo de Trabajo para Colaboradores

1.  **Clonar el repositorio:**
    ```bash
    git clone [https://github.com/usuario/proyecto.git](https://github.com/usuario/proyecto.git)
    ```
2.  **Crear una nueva rama** para tu tarea:
    ```bash
    git checkout -b feature/nueva-funcionalidad
    ```
3.  **Guardar cambios (Commit):**
    Usa mensajes claros y descriptivos (Semántica de Commits).
    ```bash
    git commit -m "feat: agrega formulario de contacto validado"
    ```
4.  **Subir cambios (Push):**
    ```bash
    git push origin feature/nueva-funcionalidad
    ```
5.  **Pull Request (PR):**
    Abre un Pull Request hacia la rama `main` o `develop` para revisión de código antes de fusionar (merge).

---

## 🚀 Instalación y Despliegue

Sigue estos pasos para ejecutar el proyecto en tu entorno local.

### Prerrequisitos
* [Software A - Ej: Node.js v14+]
* [Software B - Ej: MySQL]

### Pasos
1.  Clona el repositorio.
2.  Instala las dependencias:
    ```bash
    npm install
    # o el comando equivalente
    ```
3.  Configura las variables de entorno (renombra `.env.example` a `.env`).
4.  Inicia el servidor de desarrollo:
    ```bash
    npm start
    ```

## ✒️ Autores
* **Diego Silva, Andres Mejia, Josue Reyes, Marlon Aguilar** - *Desarrollador Principal* - [Enlace a tu perfil]

## 📄 Licencia
Este proyecto está bajo la Licencia [MIT/GPL/etc.] - mira el archivo `LICENSE.md` para detalles.
