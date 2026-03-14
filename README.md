# Simulador de Disputas VISA

Aplicación web que simula disputas de VISA sobre cargos no reconocidos por el usuario.

## Descripción

Esta aplicación es un simulador de disputas de tarjetas de crédito VISA que permite:

- **Gestionar transacciones** - Ver todas las transacciones con filtros por estado, categoría y tipo
- **Crear disputas** - Registrar disputas por diferentes motivos (fraude, cargo no reconocido, producto no recibido, etc.)
- **Consultar estado de disputas** - Seguimiento del estado de cada disputa (aprobada, pendiente, rechazada, en revisión)
- **Dashboard interactivo** - Gráficos y métricas sobre transacciones y disputas
- **Integración MCP** - Servidor MCP para interactuar con herramientas de disputas

## Características

- 50 usuarios simulados
- 1,200 transacciones diversas
- 177 disputas con estados variados
- Integración con Databricks para almacenamiento
- Servidor MCP con herramientas para gestión de disputas
- Dashboard Streamlit con gráficos interactivos

## Requisitos

- Python 3.10+
- uv (gestor de paquetes)
- Credenciales de Databricks

## Instalación

```bash
# Crear entorno virtual
uv venv

# Activar entorno virtual
.venv\Scripts\activate  # Windows
source .venv/bin/activate  # Linux/Mac

# Instalar dependencias
uv pip install -r requirements.txt
```

## Configuración

1. Crear archivo `.env` con las credenciales de Databricks:

```env
DATABRICKS_HOST=tu_host.databricks.com
DATABRICKS_TOKEN=tu_token
DATABRICKS_HTTP_PATH=/sql/1.0/warehouses/tu_warehouse
```

## Ejecución

### Opción 1: Scripts de ejecución

```bash
# Ejecutar Dashboard Streamlit
.venv\Scripts\streamlit.exe run src/ui/app.py

# Ejecutar servidor MCP
.venv\Scripts\python.exe run_mcp.py
```

### Opción 2: Scripts de Windows

```bash
# Ejecutar dashboard
run_app.bat

# Ejecutar servidor MCP
run_mcp.bat
```

### Opción 3: PowerShell

```bash
powershell -ExecutionPolicy Bypass -File start_app.ps1
powershell -ExecutionPolicy Bypass -File start_mcp.ps1
```

## Cargar datos a Databricks

```bash
.venv\Scripts\python.exe cargar_databricks_fast.py
```

## Acceso

- **Dashboard:** http://localhost:8501
- **Servidor MCP:** http://localhost:8000/mcp (requiere cliente MCP)

## Motivos de Disputa Soportados

- cargo_no_reconocido
- producto_no_recibido
- cargo_duplicado
- fraude
- cancelacion_servicio
- cantidad_incorrecta
- producto_danado
- no_autorizado

## Estructura del Proyecto

```
├── src/
│   ├── data/
│   │   ├── conexion.py       # Conexión a datos
│   │   ├── generar_datos.py # Generador de datos sintéticos
│   │   └── *.csv            # Datos locales
│   ├── mcp/
│   │   └── servidor.py       # Servidor MCP
│   └── ui/
│       └── app.py            # Dashboard Streamlit
├── .env                      # Credenciales
├── requirements.txt          # Dependencias
└── README.md
```

## Licencia

MIT
