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

## 🧪 Requisitos previos

- Tener `bash`, `curl`, `npm` y `git` instalados.
- Acceso de escritura en el proyecto.
- El backend debe estar ubicado en `src/main/webapp`.

---

## 📌 Notas

- Este script está pensado para entornos de desarrollo o staging.
- No modifica configuraciones del backend, solo el frontend.

---
