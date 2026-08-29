# API Integradora FastAPI

Este proyecto es una API REST modular construida con FastAPI para la gestión de Productos y Categorías.

## Instrucciones de Ejecución

### 1. Activar el entorno virtual

**En Linux / macOS:**
```bash
source .venv/bin/activate
```

**En Windows (Command Prompt):**
```cmd
.venv\Scripts\activate.bat
```
**En Windows (PowerShell):**
```powershell
.\.venv\Scripts\Activate.ps1
```

### 2. Navegar al directorio del proyecto

```bash
cd u1_ej_8_integrador
```

### 3. Ejecutar el servidor de desarrollo

```bash
python -m fastapi dev app/main.py
```

La API estará disponible en `http://127.0.0.1:8000`
Puedes acceder a la documentación interactiva Swagger en `http://127.0.0.1:8000/docs`
