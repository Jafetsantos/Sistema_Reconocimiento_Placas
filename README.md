# 🚗 Sistema de Reconocimiento de Placas con IA (ALPR)

![License](https://img.shields.io/badge/License-MIT-blue.svg)
![React](https://img.shields.io/badge/Frontend-React-61DAFB?logo=react)
![Flask](https://img.shields.io/badge/Backend-Flask-000000?logo=flask)
![PostgreSQL](https://img.shields.io/badge/Database-PostgreSQL-336791?logo=postgresql)
![YOLOv8](https://img.shields.io/badge/AI-YOLOv8-FF9900)
![OpenCV](https://img.shields.io/badge/Vision-OpenCV-5C3EE8?logo=opencv)

Un sistema integral para la detección y reconocimiento automático de placas vehiculares (ALPR). Utiliza Inteligencia Artificial avanzada para detectar vehículos y extraer el texto de las placas, registrando los accesos en una base de datos y proporcionando una interfaz web moderna para su administración y visualización de estadísticas.

## ✨ Características Principales

- **🤖 Detección con IA:** Utiliza **YOLOv8** para la detección precisa de placas y **EasyOCR / PyTesseract** para la extracción de texto.
- **📊 Dashboard Interactivo:** Interfaz construida con **React** y **Material-UI** para visualizar estadísticas de acceso, gráficos y métricas en tiempo real.
- **👥 Gestión de Usuarios y Vehículos:** Registro de personal, asignación de vehículos (placa, marca, modelo, color) y gestión de roles.
- **📝 Registro de Accesos:** Historial detallado de entradas y salidas de vehículos reconocidos por las cámaras.
- **🔌 API RESTful:** Backend robusto desarrollado en **Flask** con conexión a una base de datos **PostgreSQL**.

## 🏗️ Arquitectura del Proyecto

El proyecto está dividido en tres componentes principales que trabajan en conjunto:

- `escaner_placas.py`: **Terminal de Acceso (Escáner):** Aplicación de escritorio principal (Tkinter) que enciende la cámara web, detecta los vehículos mediante **YOLOv8**, extrae la placa con **EasyOCR** y registra los accesos directamente en la base de datos.
- `backend/`: **API REST (Flask):** Servidor que se conecta a la misma base de datos para proveer los datos al panel de administración web.
- `frontend/`: **Dashboard Web (React):** Interfaz gráfica para los administradores donde pueden ver estadísticas en tiempo real, gestionar usuarios y visualizar el historial de accesos.
- `modelo/`: Contiene los pesos del modelo de IA (YOLOv8 - `LP-detection.pt`) entrenado específicamente para este proyecto. Al estar optimizado y ser ligero (6 MB), ya viene incluido en el repositorio.

## 🚀 Guía de Instalación y Ejecución Paso a Paso

Para ejecutar este sistema completo en tu máquina, sigue cuidadosamente estos 4 bloques de instrucciones:

### 1. Configuración de la Base de Datos (PostgreSQL)
1. Instala PostgreSQL en tu sistema.
2. Asegúrate de configurar la contraseña del súper usuario `postgres` como `ADMIN`. (Si usas otra, deberás cambiarla en el código).
3. Abre pgAdmin o tu terminal SQL y crea una base de datos vacía llamada `placas`.
*(Nota: No necesitas crear tablas, la aplicación las crea automáticamente).*

### 2. Ejecutar la API Backend (Flask)
Este servidor es el puente entre tu base de datos y la web.
```bash
# 1. Entra a la carpeta del backend
cd backend

# 2. Crea y activa tu entorno virtual
python -m venv venv
# En Windows:
venv\Scripts\activate
# En Mac/Linux: source venv/bin/activate

# 3. Instala las dependencias
pip install -r requirements.txt

# 4. Inicia el servidor (correrá en el puerto 5000)
python app.py
```

### 3. Ejecutar el Dashboard Web (React)
Esta es la interfaz administrativa. Abre una **NUEVA** terminal para este paso:
```bash
# 1. Entra a la carpeta del frontend
cd frontend

# 2. Instala las dependencias de Node
npm install

# 3. Inicia la aplicación (correrá en el puerto 3000)
npm start
```

### 4. Ejecutar el Escáner con IA (Cámara)
Este programa físico se encarga de vigilar la entrada. Abre una **NUEVA** terminal para este paso:
```bash
# 1. Asegúrate de estar en la RAÍZ del proyecto (no en backend ni frontend)
# 2. Activa el mismo entorno virtual del backend
# En Windows:
backend\venv\Scripts\activate

# 3. Ejecuta la aplicación de escritorio
python escaner_placas.py
```
*(Nota: La primera vez que ejecutes este comando, el sistema puede tardar varios minutos en iniciar, ya que la librería EasyOCR descargará automáticamente los modelos base de reconocimiento óptico de caracteres desde internet).*

Se abrirá una ventana encendiendo tu cámara web. ¡Muestra una placa a la cámara y verás cómo se registra!


