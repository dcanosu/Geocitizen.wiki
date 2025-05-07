# 🚀 Script de despliegue del frontend - Geocitizen

Este script automatiza el proceso de compilación del frontend de Geocitizen y su despliegue al backend (Java - Tomcat).

---

## 📂 Ruta esperada del proyecto

Se espera que el proyecto esté clonado con la siguiente estructura:

```
geocitizen/
├── front-end/
├── src/
│   └── main/
│       └── webapp/
```

---

## 💻 Uso

```bash
./deploy_frontend.sh <RUTA_ABSOLUTA_DEL_PROYECTO> [URL_DEL_BACKEND]
```

- `RUTA_ABSOLUTA_DEL_PROYECTO`: Ruta absoluta al directorio del proyecto Geocitizen.
- `URL_DEL_BACKEND`: (Opcional) URL base del backend donde se consumirán las APIs. Por defecto: `http://localhost:8080/citizen`.

---

## ⚙️ Funcionalidad

Este script realiza los siguientes pasos:

1. **Actualiza la versión de vue-material** en `package.json` (si es necesario).
2. **Modifica la URL del backend** en `main.js`.
3. **Instala NVM y Node.js v14** si no están presentes.
4. **Instala dependencias npm**.
5. **Ejecuta el build de producción** con `npm run build`.
6. **Corrige las rutas relativas en `index.html`** para evitar errores en producción.
7. **Mueve el contenido compilado (`dist/`) al directorio del backend** (`src/main/webapp`).

---

## 📄 Contenido del script (`deploy_frontend.sh`)

```bash
#!/bin/bash

# Colors
GREEN="\033[0;32m"
YELLOW="\033[1;33m"
NC="\033[0m"

PROJECT_FOLDER_PATH="$1"
DEPLOYMENT_URL="${2:-http://localhost:8080/citizen}"
FRONTEND_PATH="$PROJECT_FOLDER_PATH/front-end"

usage() {
    echo -e "${YELLOW}Usage: $0 <PROJECT_FOLDER_PATH> [DEPLOYMENT_URL]${NC}"
    exit 1
}

if [ "$#" -lt 1 ]; then
    usage
fi

set_vue_material_new_version() {
    sed -i 's/"vue-material": "\^1\.0\.0-beta-7"/"vue-material": "^1.0.0-beta-11"/' "$FRONTEND_PATH/package.json"
}

set_server_url() {
    sed -i "s|export const backEndUrl = .*|export const backEndUrl = '$DEPLOYMENT_URL'|" "$FRONTEND_PATH/src/main.js"
}

install_nvm_and_node() {
    if ! command -v nvm &> /dev/null; then
        curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
        export NVM_DIR="$HOME/.nvm"
        [ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"
    fi

    nvm install 14
    nvm use 14
}

install_npm_dependencies() {
    cd "$FRONTEND_PATH" || exit
    npm install
}

build_frontend() {
    cd "$FRONTEND_PATH" || exit
    npm run build
}

fix_index_html_paths() {
    sed -i 's|<script type=text/javascript src=|<script type=text/javascript src=./|g' "$FRONTEND_PATH/dist/index.html"
    sed -i 's|<link href=|<link href=./|g' "$FRONTEND_PATH/dist/index.html"
}

move_frontend_to_backend() {
    rm -rf "$PROJECT_FOLDER_PATH/src/main/webapp/static"
    rm -f "$PROJECT_FOLDER_PATH/src/main/webapp/index.html"
    cp -r "$FRONTEND_PATH/dist/static" "$PROJECT_FOLDER_PATH/src/main/webapp"
    cp "$FRONTEND_PATH/dist/index.html" "$PROJECT_FOLDER_PATH/src/main/webapp"
}

set_vue_material_new_version
set_server_url
install_nvm_and_node
install_npm_dependencies
build_frontend
fix_index_html_paths
move_frontend_to_backend
```

---

## 🧪 Requisitos previos

- Tener `bash`, `curl`, `npm` y `git` instalados.
- Acceso de escritura en el proyecto.
- El backend debe estar ubicado en `src/main/webapp`.

---

## 📌 Notas

- Este script está pensado para entornos de desarrollo o staging.
- No modifica configuraciones del backend, solo el frontend.

---
