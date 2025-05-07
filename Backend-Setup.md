
# 🛠️ Wiki: Backend Deployment Geocitizen

## 📄 General Description

This script `backend.sh` automates the installation and deployment of the **Geocitizen** project backend in an Ubuntu environment with PostgreSQL, Tomcat, and Maven. It handles installing dependencies, cloning the project, configuring the database, adjusting project files, and deploying the application on Tomcat.

---

## 📁 Contenido del Script

### 🎨 Variables de Configuración

| Variable        | Descripción                        |
|----------------|------------------------------------|
| `DB_NAME`       | Nombre de la base de datos a crear |
| `DB_USER`       | Usuario de PostgreSQL              |
| `DB_PASS`       | Contraseña del usuario PostgreSQL  |
| `TOMCAT_USER`   | Usuario para acceder a Tomcat      |
| `TOMCAT_PASS`   | Contraseña del usuario Tomcat      |
| `APP_URL`       | URL del repositorio de la app      |

---

## 🔧 Funcionalidades

### 1. **Instalar Dependencias**
Instala herramientas necesarias: Java, Maven, PostgreSQL, Git y Tomcat 10.

```bash
install_dependencies
```

---

### 2. **Configurar PostgreSQL**
Crea una base de datos y un usuario con permisos adecuados.

```bash
configure_postgres
```

Acciones:
- Crea rol de PostgreSQL
- Crea base de datos
- Da permisos de creación de bases de datos

---

### 3. **Configurar Tomcat**
Agrega usuario administrador al archivo `tomcat-users.xml` para habilitar el acceso a las interfaces administrativas.

```bash
configure_tomcat
```

Roles configurados:
- `manager-gui`
- `manager-script`

---

### 4. **Clonar la Aplicación**
Clona el repositorio de Geocitizen y accede al directorio clonado.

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
