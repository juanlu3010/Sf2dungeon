# Sf2dungeon

Instrumento VST3 para Windows (64 bits), por **akajuanlul4**: sampler con soporte SF2, sintetizador, acordes, arpegiador, seis efectos y cinco skins.

![Skin Sangre](sangre.png)

## Instalar

1. Descarga `Sf2dungeon-VST3-Windows.zip` (ábrelo aquí en GitHub y pulsa el botón de descarga).
2. Descomprímelo y copia la carpeta `Sf2dungeon.vst3` entera en `C:\Program Files\Common Files\VST3`.
3. Vuelve a escanear los plugins en tu DAW. Aparece entre los instrumentos, del fabricante *akajuanlul4*.

El plugin no está firmado, así que Windows puede mostrar un aviso.

## Primeros pasos

- Elige un preset arriba, en el centro. Con **Lluvia de sangre**, mantén pulsada una sola tecla.
- Arrastra a la ventana un SF2, WAV, AIFF, FLAC, MP3 u OGG para usar tus propios sonidos.
- **Invocar** crea un sonido al azar.
- Las gemas de arriba a la izquierda cambian la skin: Sangre, Cripta, Forja, Cueva helada y Pantano tóxico.
- Doble clic en un mando para devolverlo a su valor inicial.

Los proyectos guardan la ruta de tus SF2 y audios, no los archivos: no los muevas de sitio.

## Código fuente

Está en `Sf2dungeon-codigo-fuente.zip`. Para compilarlo hacen falta las Build Tools de C++ de Visual Studio 2022 y [JUCE 9.0.7](https://github.com/juce-framework/JUCE/releases/tag/9.0.7) descomprimido en `sdk\JUCE`. Después, ejecuta `compilar.ps1`.

## Licencia

Usa JUCE bajo la licencia [AGPLv3](https://www.gnu.org/licenses/agpl-3.0.html), así que Sf2dungeon se comparte con esa misma licencia.
