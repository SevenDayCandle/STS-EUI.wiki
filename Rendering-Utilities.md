# Altering Rendering Calls

## Blending Modes

EUIRenderHelpers.BlendingMode is an enum of helpers that can be used to wrap rendering calls with specific blending styles. The following blending modes are currently available:
- **Normal**
- **NormalPreMultiplied**
- **Glowing**
- **GlowingPreMultiplied**
- **Overlay**
- **Multiply**
- **Screen**
- **Mask**
- **MaskBlend**

## Shader Modes

EUIRenderHelpers.BlendingMode is an enum of helpers that can be used call a batch of rendering calls with a specific shader. The following shaders are currently available:
- **Normal**
- **Grayscale**
- **Invert**
- **Sepia**
- **Bright**
- **Colorize**
- **Glitch**
- **Rainbow**
- **RainbowVertical**

## Rendering with Modes

Both enums sport the following methods to wrap rendering calls:

Name | Parameters | Description
--- | --- | ---
draw | `sb` (SpriteBatch), `drawImpl` (ActionT1<SpriteBatch>) | Applies the blending mode or shader mode to the SpriteBatch calls specified by drawImpl. ActionT1<SpriteBatch> is a functional interface taking in a SpriteBatch.
draw | `sb` (PolygonalSpriteBatch), `drawImpl` (ActionT1<PolygonalSpriteBatch>) | Applies the blending mode or shader mode to the PolygonalSpriteBatchcalls specified by drawImpl. ActionT1<PolygonalSpriteBatch> is a functional interface taking in a PolygonalSpriteBatch.