# Export/Import #
Head and body models in Rugby 06 and Rugby 08 do not include the skeleton, so it must be added during the export:
```
-skeleton "data\skeleton\rugby\head_temp.o"
```
On import, the skeleton must be disabled:
```
-skeletonData none
```

# Shaders #
## Rugby 2005 ##
* Gouraud
* Gouraud.Transparent
* LitGouraud
* Texture
* LitTexture
* IrradLitTexture2x
* IrradLitTextureEnvmap
* PlanarShadow
* Gouraud_Skin
* LitGouraud_Skin
* IrradLitTexture_Skin
* IrradLitTexture2x_Skin
* IrradLitTexture2Alpha2x_Skin
* PlanarShadow_Skin

## Rugby 06 ##
* Gouraud
* Gouraud.Transparent
* LitGouraud
* Texture
* Texture2x
* Texture2x.Transparent
* LitTexture
* IrradLitTexture2x
* IrradLitTextureEnvmap
* LitTextureIrradSkinSubSurfSpec
* LitTexture2IrradSkinSubSurfSpec
* LitTexture2IrradSkinSubSurfSpec.Transparent
* PlanarShadow
* MowPattern
* ScrollTexture2x
* Gouraud_Skin
* LitGouraud_Skin
* IrradLitTexture_Skin
* IrradLitTexture2x_Skin
* IrradLitTexture2Alpha2x_Skin
* PlanarShadow_Skin

## Rugby 08 ##
* Gouraud
* Gouraud.Transparent
* LitGouraud
* LitGlobe
* Texture
* Texture2x
* Texture2x.Transparent
* LitTexture
* IrradLitTexture2x
* IrradLitTextureEnvmap
* LitTextureIrradSkinSubSurfSpec
* LitTexture2IrradSkinSubSurfSpec
* LitTexture2IrradSkinSubSurfSpec.Transparent
* PlanarShadow
* MowPattern
* ScrollTexture2x
* Gouraud_Skin
* LitGouraud_Skin
* IrradLitTexture_Skin
* IrradLitTexture2x_Skin
* IrradLitTexture2Alpha2x_Skin
* PlanarShadow_Skin