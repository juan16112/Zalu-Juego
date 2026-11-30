# Mareas de Galápagos — El Viaje de Zalu

Prototipo de videojuego 3D educativo estilizado desarrollado en **Unreal Engine 5.8 (C++)** y **Blender 5.3**, ambientado en las Islas Galápagos.

## Descripción
Controlas a **Zalu**, un joven lobo marino curioso que recorre **Bahía Volcánica** (Nivel 1, recorrido continuo ascendente en "S" y espiral de **~102 × 68 m** dividido en 3 zonas):
1. **Playa y Poza Cristalina:** deslizamiento rápido en agua somera turquesa con *splash*, 14 mangles rojos, muelle de madera, limpieza de **10 residuos plásticos** (`E`) y **3 boyas empujables**.
2. **Sendero de Lava, Manglares y Cactus:** 2 escaleras volcánicas, barandas de cuerda, 18 cactus endémicos, fauna animada con **7 fichas turísticas educativas automáticas** e hitos activables por ladrido (`F`).
3. **Mirador y Colonia Final:** meseta volcánica a +6.8 m con vista al océano y acantilados lejanos, donde 4 lobos marinos aguardan el saludo final con fanfarria de victoria.

## Controles
- **`W A S D`**: Mover a Zalu
- **Mouse**: Cámara en tercera persona
- **`Espacio`**: Salto corto
- **`E`**: Recolectar residuos plásticos
- **`F`**: Ladrar (activar hitos de caracola y saludar a la colonia final)

## Estructura del Proyecto
- `Source/juego_Zalu/Zalu/`: Arquitectura C++ de gameplay, animación, audio y HUD (`AZaluCharacter`, `AZaluGameMode`, `AShallowWaterZone`, `UZaluHUDWidget`, etc.).
- `Source/Blender/Assets/` y `Source/Exports_UE5/`: Modelos 3D estilizados, animaciones FBX, texturas PBR 2K y 7 audios WAV estilizados.
- `Source/Scripts_UE5/`: Scripts Python de automatización y ensamblado para Unreal Editor.
- `Content/Galapagos/`: Assets importados y mapa jugable principal `Maps/Lvl_BahiaVolcanica.umap`.
- `Docs/index.html` y `Docs/demo_zalu_1024x768.mp4`: Sitio web de documentación y video demostrativo (`1024 × 768 px`, MP4) preparados para **GitHub Pages**.

## Publicación en GitHub Pages
1. Sube el repositorio a GitHub (el archivo `.gitignore` ya excluye `Binaries/`, `Intermediate/`, `DerivedDataCache/` y `Saved/`).
2. Renombra la carpeta `Docs/` a **`docs/`** (en minúsculas) para que GitHub Pages la detecte automáticamente.
3. En tu repositorio de GitHub ve a **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: `main` / `/docs` → Save**.
