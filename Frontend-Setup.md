# 🚀 Frontend Deployment Script - Geocitizen

This script automates the process of building the Geocitizen frontend and deploying it to the backend (Java - Tomcat).

---

## 📂 Expected Project Structure

The project is expected to be cloned with the following structure:

```
geocitizen/
├── front-end/
├── src/
│   └── main/
│       └── webapp/
```

---

## 💻 Usage

```bash
./deploy_frontend.sh <RUTA_ABSOLUTA_DEL_PROYECTO> [URL_DEL_BACKEND]
```

- `RUTA_ABSOLUTA_DEL_PROYECTO`: Absolute path to the Geocitizen project directory.
- `URL_DEL_BACKEND`: Base URL of the backend where the APIs are consumed. Default: http://localhost:8080/citizen.

---

## ⚙️ Functionality

This script performs the following steps:

1. **Updates the vue-material version in package.json (if needed)..
2. **Modifies the backend URL in main.js.
3. **Installs NVM and Node.js v14 if not present.
4. **Installs Python 2.7 with pyenv
5. **Installs npm dependencies.
6. **Runs the production build with `npm run build`
7. **Fixes relative paths in index.html to avoid production errors.
8. **Moves the compiled content (dist/) to the backend directory (src/main/webapp).

---

## 🧪 Requisitos previos

- Have `bash`, `curl`, y `git` installed.
- Write access to the project.

---

## 📌 Notas

- This script is intended for development or staging environments

---
