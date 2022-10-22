## Rendering with Shaders

```
    public void render(SpriteBatch sb)
    {
        Color color = Color.RED;
        STSRenderUtils.BlendingMode mode = STSRenderUtils.BlendingMode.Glowing;
        STSRenderUtils.DrawBrighter(sb, color, (spritebatch) -> YourRenderingFunction(spritebatch, ...)); // Uses colorful-gdx's RBGA colorspace to allow for brightening images
        STSRenderUtils.DrawColored(sb, color, (spritebatch) -> YourRenderingFunction(spritebatch, ...)); // Uses the default libgdx coloring method
        STSRenderUtils.DrawColorized(sb, color, (spritebatch) -> YourRenderingFunction(spritebatch, ...)); // Uses colorful-gdx's colorize shader to achieve better colorization
        STSRenderUtils.DrawGrayscale(sb, (spritebatch) -> YourRenderingFunction(spritebatch, ...)); // Draw an image in black-and-white
        STSRenderUtils.DrawWithShader(sb, shader, (spritebatch) -> YourRenderingFunction(spritebatch, ...)); // Use any shader you want to render an image
        STSRenderUtils.DrawGlowing(sb, (spritebatch) -> YourRenderingFunction(spritebatch, ...)); // Use a "color dodge" blending mode to render your image
        STSRenderUtils.DrawBlended(sb, mode, (spritebatch) -> YourRenderingFunction(spritebatch, ...)); // Use any available mode to render your image
    }
```