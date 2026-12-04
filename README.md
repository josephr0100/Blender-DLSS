# Blender 5.3 DLSS Render

[Descargar ZIP para Windows x64 / Download](https://github.com/josephr0100/Blender-DLSS/releases/latest/download/Blender-5.3-DLSS-Render-Windows-x64.zip) · [Versiones / Releases](https://github.com/josephr0100/Blender-DLSS/releases) · [Historial / Changelog](CHANGELOG.md)

Compilación experimental de Blender 5.3.0 con **NVIDIA DLSS Ray Reconstruction en el render final de Cycles**. Incluye DLAA a resolución nativa y modos de escalado DLSS. Requiere Windows x64, una GPU NVIDIA GeForce RTX y un controlador NVIDIA actualizado.

1. Extrae el ZIP completo en una carpeta nueva y abre `blender.exe`. La carpeta `portable` viene vacía. Blender guardará ahí tus propios ajustes, sin cargar los de otra instalación.
2. En **Edit → Preferences → System → Cycles Render Devices**, selecciona **OptiX** y habilita tu GPU RTX.
3. En **Render Properties**, elige **Cycles** y **GPU Compute**.
4. En **Sampling → Render**, activa **Denoise**, selecciona **DLSS** y elige el modo DLSS. Presiona **F12** para renderizar.

Para animaciones lentas o planos estáticos, se recomienda activar **Use Animated Seed** en **Sampling → Advanced** (el icono de reloj junto a **Seed**). Esto cambia el patrón de muestreo en cada fotograma y puede hacer visible el ruido entre fotogramas. [Manual de Blender](https://docs.blender.org/manual/en/4.5/render/cycles/render_settings/sampling.html#advanced)

## English

Experimental Blender 5.3.0 build with **NVIDIA DLSS Ray Reconstruction for Cycles final renders**. It supports native-resolution DLAA and DLSS upscaling modes. Requires Windows x64, an NVIDIA GeForce RTX GPU, and an up-to-date NVIDIA driver.

Extract the entire ZIP into a new folder and launch `blender.exe`. The `portable` folder starts empty and stores your settings independently of other Blender installations. Enable your RTX GPU under **Preferences → System → Cycles Render Devices → OptiX**. Set the render engine to **Cycles** and the device to **GPU Compute**. Under **Sampling → Render**, enable **Denoise**, select **DLSS**, choose a mode, and render with **F12**.

For slow-moving animations or static shots, enable **Use Animated Seed** in **Sampling → Advanced** (the clock icon next to **Seed**). This changes the sampling pattern every frame and can make frame-to-frame noise visible. [Blender Manual](https://docs.blender.org/manual/en/4.5/render/cycles/render_settings/sampling.html#advanced)

## Build and license

See [Windows build instructions and source provenance](BUILDING-DLSS.md). Blender is distributed under the [GNU GPL](COPYING). Individual files retain their original license notices. This is an unofficial build.
