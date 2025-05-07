
# 🛠️ Wiki: Backend Deployment Geocitizen

## 📄 General Description

This script `backend.sh` automates the installation and deployment of the **Geocitizen** project backend in an Ubuntu environment with PostgreSQL, Tomcat, and Maven. It handles installing dependencies, cloning the project, configuring the database, adjusting project files, and deploying the application on Tomcat.

---

## 📁 Script Content

### 🎨 Configuration Variables

| Variable        | Description                        |
|-----------------|------------------------------------|
| `DB_NAME`       | Database name                      |
| `DB_USER`       | PostgreSQL User                    |
| `DB_PASS`       | PostgreSQL User Password           |
| `TOMCAT_USER`   | Tomcat User                        |
| `TOMCAT_PASS`   | Tomcat User Password               |
| `APP_URL`       | App Repository Url.                |

---

## 🔧 Features

### 1. **Install Dependencies**
Installs required tools: Java, Maven, PostgreSQL, Git, and Tomcat 10.

```bash
install_dependencies
```

---

### 2. **Configure PostgreSQL**
Creates a database and a user with proper permissions.

```bash
configure_postgres
```

Actions:
- Creates PostgreSQL role
- Creates database
- Grants database creation permissions

---

### 3. **Configure Tomcat**
Adds an admin user to the `tomcat-users.xml` file to enable access to admin interfaces.

```bash
configure_tomcat
```

---

### 4. **Clone the Application**
Clones the Geocitizen repository and enters the cloned directory.

```bash
clone_app
```

---

### 5. **Configurar Propiedades de la Aplicación**
Sección placeholder para editar archivos de configuración como `application.properties` o `persistence.xml`.

```bash
configure_application_properties
```

> 📌 *Nota: Esta función aún no está implementada.*

---

### 6. **Modificar `pom.xml`**
Corrige dependencias faltantes o con errores de versión en el archivo Maven (`pom.xml`).

```bash
modify_pom
```

Cambios:
- Añade repositorio Maven Central (HTTPS)
- Corrige `servlet-api` → `javax.servlet-api`
- Fija versión de dependencia de Facebook a `2.0.3.RELEASE`
- Corrige error de tipografía en `security.gauth2` → `security.oauth2`

---

### 7. **Compilar el Proyecto**
Construye el proyecto usando Maven.

```bash
build_app
```

Resultado: genera el archivo `citizen.war` en el directorio `target`.

---

### 8. **Desplegar la Aplicación**
Copia el archivo `citizen.war` al directorio de despliegue de Tomcat y reinicia los servicios.

```bash
deploy_app
```

Pasos:
- Detiene Tomcat
- Elimina versión anterior del `war`
- Copia nuevo `.war`
- Cambia permisos
- Reinicia Tomcat y PostgreSQL

---

## 📝 Requisitos Previos

- Ubuntu 22.04 o superior (idealmente 24.04)
- Acceso sudo
- Conexión a internet (para clonar repositorio e instalar paquetes)

---

## 🚀 Ejecución del Script

```bash
chmod +x backend.sh
./backend.sh
```

> 🔐 Asegúrate de correrlo como usuario con privilegios sudo o superusuario.

---

## 🧩 Pendientes o Mejoras

- Implementar `configure_application_properties` para definir configuración del entorno.
- Validar si el puerto de Tomcat está disponible.
- Manejar errores si el proyecto ya está clonado.
- Añadir `check` para servicios ya instalados.
