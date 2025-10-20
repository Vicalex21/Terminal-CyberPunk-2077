# 🎨 Personalización de PowerShell / Windows Terminal (Fondo GIF)

Este proyecto contiene los archivos necesarios para personalizar la apariencia de **PowerShell** o **Windows Terminal**, incluyendo un **fondo animado con GIF**.

---

## 📂 Ubicación del archivo

Copia esta carpeta (o los archivos dentro de ella) en la siguiente ruta de tu PC:

%LOCALAPPDATA%\Packages\Microsoft.WindowsTerminal_8wekyb3d8bbwe\LocalState


> 💡 `%LOCALAPPDATA%` se traduce automáticamente a `C:\Users\TU_USUARIO\AppData\Local`.

---

## 🪄 Pasos para instalar

1. **Clonar o descargar el proyecto** desde GitHub:

```bash
git clone https://github.com/tuusuario/tu-repositorio.git


Abrir la carpeta del proyecto descargado:

cd tu-repositorio


Copiar los archivos a la carpeta de configuración de Windows Terminal:

Copy-Item * "$env:LOCALAPPDATA\Packages\Microsoft.WindowsTerminal_8wekyb3d8bbwe\LocalState" -Recurse


Abrir Windows Terminal o PowerShell, y verificar que la personalización esté activa.
