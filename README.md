# VisionFX — Motor AR Facial en Tiempo Real

![C++17](https://img.shields.io/badge/C%2B%2B-17-00599C?style=flat-square&logo=cplusplus)
![OpenGL](https://img.shields.io/badge/OpenGL-3.3%20Core-5586A4?style=flat-square&logo=opengl)
![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat-square&logo=python)
![Performance](https://img.shields.io/badge/FPS-60--80%2B-brightgreen?style=flat-square)
![Award](https://img.shields.io/badge/UTEC%202026-Podio%20Computaci%C3%B3n%20Gr%C3%A1fica-gold?style=flat-square)

**Pipeline de Realidad Aumentada facial a 60–80+ FPS** construido desde cero sobre un motor híbrido **C++17 / OpenGL 3.3** y **Python (PyQt6, MediaPipe, OpenCV)** con transferencia de memoria sin copias (`pybind11`) y composición 100% en GPU. Proyecto desarrollado para el curso de Computación Gráfica (UTEC), reconocido en el **podio de mejores proyectos del ciclo**.

<!-- Reemplaza esta ruta con un GIF grabado de 5-8s mostrando el cambio de cascos, shaders y linterna -->
<p align="center">
  <img src="docs/media/demo_visionfx.gif" alt="Demo en tiempo real de VisionFX" width="760">
</p>

### Modos de Renderizado (Uber-Shader GLSL)

| Realista + Iluminación Adaptativa (`F1`) | Cel-Shading / Cómic (`F2`) | Cyberpunk / Holograma (`F3`) |
| :---: | :---: | :---: |
| <img src="docs/media/modo_realista.png" width="240"> | <img src="docs/media/modo_celshading.png" width="240"> | <img src="docs/media/modo_cyberpunk.png" width="240"> |
| Blinn-Phong de doble lóbulo, *tone mapping* suave y seguimiento de linterna en tiempo real. | Cuantización de luz en 3 bandas y detección de siluetas por producto punto ($\mathbf{N}\cdot\mathbf{V} < 0.22$). | Transparencia Fresnel en bordes, *micro-scanlines* y sobrecarga reactiva al abrir la boca. |

---

## Arquitectura y Características Clave

| Módulo | Tecnología | Función en el Pipeline |
| :--- | :--- | :--- |
| **Tracking 6-DoF & Estabilización** | Python, MediaPipe, OpenCV | Extracción de *landmarks* faciales, resolución iterativa `solvePnP` y **Filtro One-Euro** desacoplado para eliminar vibración (*jitter*) sin latencia. |
| **Estimación de Luz Dinámica** | C++ (`LightEstimator.cpp`) | Umbralización adaptativa del 20% superior y momentos espaciales proyectados en View Space; distingue luz de aula frente a linterna puntual. |
| **Motor Gráfico & Composición** | C++17, OpenGL 3.3, Assimp | Renderizado en dos pasadas (*Fullscreen Quad* + malla 3D) dentro de un único FBO, normalización **Auto-AABB** y caché en VRAM. |
| **Interacción & Calibración** | PyQt6, `pybind11`, Blender `bpy` | Botones virtuales *touchless* por diferencia óptica entre fotogramas, calibración espacial persistente (`calibration.json`) y assets procedurales. |

---

## Controles e Interacción

* **Cambio de Shader:** `F1` / `1` (Realista) · `F2` / `2` (Cel-Shading) · `F3` / `3` (Cyberpunk)
* **Interacción sin contacto:** Pasa la mano sobre los recuadros superiores en pantalla para alternar cascos o shaders mediante diferencia óptica; abre la boca para activar la onda de plasma (`u_Surge`).
* **Calibración en vivo:** `T` (Trasladar) · `R` (Rotar) · `S` (Escalar) + teclas direccionales (guardado automático por modelo).

---

## Instalación y Ejecución (Linux)

> **Nota de plataforma:** Desarrollado y validado nativamente en **Linux (Ubuntu 22.04 / Pop!_OS 24.04)** con OpenGL 3.3 Core Profile. En Windows o macOS requiere compilación nativa con CMake/GLFW y permisos explícitos de cámara en la terminal (no se recomienda WSL 2 debido a limitaciones de acceso directo a webcams UVC).

1. **Instalar dependencias del sistema:**
   ```bash
   sudo apt update && sudo apt install -y build-essential cmake libgl1-mesa-dev libglfw3-dev libopencv-dev
   ```
2. **Configurar el entorno virtual de Python:**
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   pip install --upgrade pip
   pip install -r requirements.txt
   ```
3. **Compilar el núcleo C++ (ar_helmet_core) y enlazarlo:**
   ```bash
   cmake -B build -S . -DCMAKE_BUILD_TYPE=Release
   cmake --build build -j$(nproc)
   cp build/core_engine/ar_helmet_core*.so .
   ```
4. **Ejecutar la aplicación:**

   ```bash
   python3 -m app_ui.main
   ```
## Estructura del Proyecto

```text
VisionFX/
├── core_engine/          # Motor nativo en C++17 y OpenGL 3.3
│   ├── bindings/         # Interfaz pybind11 (C++ <-> Python sin copia de frames)
│   ├── include/          # Cabeceras del renderer, cargador Assimp y estimador de luz
│   ├── shaders/          # Shaders GLSL (Uber-Shader Realista, Cel-Shading y Cyberpunk)
│   └── src/              # Implementación OpenGL, Auto-AABB y LightEstimator
├── app_ui/               # Captura de cámara en hilo dedicado, MediaPipe, Filtro 1-Euro y GUI PyQt6
├── assets/models/        # Cascos 3D cerrados (.obj / .mtl) generados proceduralmente en Blender
├── docs/media/           # Capturas y demostraciones del pipeline
├── CMakeLists.txt        # Configuración de compilación del módulo nativo
└── requirements.txt      # Dependencias del entorno Python
```