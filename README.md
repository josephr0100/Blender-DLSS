# Blender 5.3 DLSS Render

[Descargar ZIP para Windows x64 / Download](https://github.com/josephr0100/Blender-DLSS/releases/latest/download/Blender-5.3-DLSS-Render-Windows-x64.zip) · [Versiones / Releases](https://github.com/josephr0100/Blender-DLSS/releases) · [Historial / Changelog](CHANGELOG.md)

Compilación experimental de Blender 5.3.0 con **NVIDIA DLSS Ray Reconstruction en el render final de Cycles**. Incluye DLAA a resolución nativa y modos de escalado DLSS. Requiere Windows x64, una GPU NVIDIA GeForce RTX y un controlador NVIDIA actualizado.

1. Descarga y extrae el ZIP completo. Abre `blender.exe`.
2. En **Edit → Preferences → System → Cycles Render Devices**, selecciona **OptiX** y habilita tu GPU RTX.
3. En **Render Properties**, elige **Cycles** y **GPU Compute**.
4. En **Sampling → Render**, activa **Denoise**, selecciona **DLSS** y elige el modo DLSS. Presiona **F12** para renderizar.

## English

Experimental Blender 5.3.0 build with **NVIDIA DLSS Ray Reconstruction for Cycles final renders**. It supports native-resolution DLAA and DLSS upscaling modes. Requires Windows x64, an NVIDIA GeForce RTX GPU, and an up-to-date NVIDIA driver.

Extract the entire ZIP and launch `blender.exe`. Enable your RTX GPU under **Preferences → System → Cycles Render Devices → OptiX**. Set the render engine to **Cycles** and the device to **GPU Compute**. Under **Sampling → Render**, enable **Denoise**, select **DLSS**, choose a mode, and render with **F12**.

## Build and license

See [Windows build instructions and source provenance](BUILDING-DLSS.md). Blender is distributed under the [GNU GPL](COPYING). Individual files retain their original license notices. This is an unofficial build.
