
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

### 5. **Configure Application Properties**
Placeholder section to edit configuration files like application.properties or persistence.xml.

```bash
configure_application_properties
```

> 📌 *Note: This function is not yet implemented.*

---

### 6. **Modify `pom.xml`**
Fixes missing or version-error dependencies in the Maven `pom.xml` file.

```bash
modify_pom
```

Changes:
- Adds Maven Central repository (HTTPS)
- Fixes `servlet-api` → `javax.servlet-api`
- Sets Facebook dependency version to `2.0.3.RELEASE`
- Fixes typo `security.gauth2` → `security.oauth2`

---

### 7. **Build the Project**
Builds the project using Maven.

```bash
build_app
```

Result: generates the `citizen.war` file in the `target` directory.

---

### 8. **Deploy the Application**
Copies the `citizen.war` file to Tomcat’s deployment directory and restarts services.

```bash
deploy_app
```

Steps:
- Stops Tomcat
- Deletes old `.war` version
- Copies new `.war`
- Changes permissions
- Restarts Tomcat and PostgreSQL

---

## 📝 Prerequisites

- Ubuntu 22.04 or higher (ideally 24.04)
- Sudo access
- Internet connection (to clone the repository and install packages)

---

## 🚀 Running the Script

```bash
chmod +x backend.sh
./backend.sh
```

> 🔐 Make sure to run it as a user with sudo privileges or as superuser.

---

## 🧩 Pending Tasks or Improvements

- Implement `configure_application_properties` to define environment configuration.
- Validate if the Tomcat port is available.
- Handle errors if the project is already cloned.
- Add check for already installed services.
