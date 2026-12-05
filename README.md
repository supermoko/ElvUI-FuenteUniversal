# ElvUI 2.76 — Fuente Universal

Añade la fuente **"Universal"** a **ElvUI 2.76** para **World of Warcraft 5.4.8** (Mists of Pandaria). Muestra bien los nombres y el chat en **latín, cirílico (ruso), griego, chino, japonés y coreano**, que las fuentes normales de un cliente occidental no pueden mostrar.

**Preparado por:** warrinton — Discord: @warrinton

## Descargas
- **Fuente Universal para ElvUI 2.76:** [descargar zip](https://github.com/supermoko/ElvUI-FuenteUniversal/archive/refs/heads/main.zip) · [cómo instalarla](#instalación)

## Qué contiene
Solo los archivos que cambian o faltan en ElvUI 2.76:

| Archivo | Qué es |
|---|---|
| `ElvUI/Media/SharedMedia.lua` | Archivo de ElvUI 2.76 con una línea añadida que registra la fuente "Universal" |
| `ElvUI/Media/Fonts/UnicodeFont.ttf` | La fuente (nuevo) |
| `ElvUI/Media/Fonts/UnicodeFont-LICENSE.txt` | La licencia de la fuente (nuevo) |

## Requisitos
- **ElvUI 2.76** para WoW 5.4.8 ya instalado. El `SharedMedia.lua` es el de esa versión: no lo uses con otra versión de ElvUI.

## Instalación
1. Descarga la fuente: **[ElvUI-FuenteUniversal (zip)](https://github.com/supermoko/ElvUI-FuenteUniversal/archive/refs/heads/main.zip)**.
2. Descomprime el zip. Dentro de la carpeta `ElvUI-FuenteUniversal-main` está la carpeta `ElvUI`: cópiala dentro de `World of Warcraft\Interface\AddOns\`.
3. Cuando pregunte, acepta **reemplazar** los archivos.
4. Entra al juego. En la configuración de ElvUI (`/ec`), elige la fuente **Universal** donde la quieras usar (General, chat, marcos de unidad, placas de nombre...).

También aparece en cualquier otro addon que use LibSharedMedia.

## Cambio en `SharedMedia.lua`
Se añade esta línea junto a las demás fuentes:

```lua
LSM:Register("font", "Universal", [[Interface\AddOns\ElvUI\Media\Fonts\UnicodeFont.ttf]], LSM.LOCALE_BIT_western + LSM.LOCALE_BIT_ruRU + LSM.LOCALE_BIT_koKR + LSM.LOCALE_BIT_zhCN + LSM.LOCALE_BIT_zhTW)
```

## Créditos
- **ElvUI** es de sus autores (Elv y el equipo de Tukui; esta versión: Elv, Bunny, Apollyon). Este repositorio no está afiliado con ellos; ElvUI se descarga aparte.
- **Fuente "Universal"**: Roboto Condensed (© Google, licencia Apache 2.0) con los caracteres chinos, japoneses y coreanos de Noto Sans CJK SC (© 2014-2021 Adobe, licencia SIL Open Font License 1.1). La fuente combinada se distribuye bajo la SIL Open Font License 1.1: ver [`UnicodeFont-LICENSE.txt`](ElvUI/Media/Fonts/UnicodeFont-LICENSE.txt).

World of Warcraft y Blizzard Entertainment son marcas registradas de Blizzard Entertainment, Inc.
