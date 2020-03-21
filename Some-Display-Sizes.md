If you want to work with the VIS with absolute instead of relative coordinates, it is necessary to know how big different screens are. Therefore here are some screens that are often used, with their sizes. In each case the size is given by the size of the view, not the texture size. Because some screens only show a section of the respective texture.

The simples way to find out the size of the visible area is to use the [test](https://github.com/dmorigin/se_mod_vis/wiki/Graphic-Test] screen:
```
display:0

graphic:test
```

***

**Note:**
At Version 0.40 it is possible to fix the visible size over the system configuration. If you use some LCD Mods you can use this system to fix the size himself. See the [documentation](https://github.com/dmorigin/se_mod_vis/wiki/System-configuration).

***

**Note:**
The flight seat is rather small in scale and is not 100% correctly aligned. The texture size is 512x128. But the height of the viewing area is exactly 113 pixels high.

***

## Code

To output the texture and view size in pixels, you can use the following code:

```csharp
public void Main(string argument, UpdateType updateSource)
{
	List<IMyTextSurface> surfaces = new List<IMyTextSurface>();
	GridTerminalSystem.GetBlocksOfType<IMyTerminalBlock>(null, (block) =>
	{
		IMyTextSurface surface = block as IMyTextSurface;
		if (surface != null)
			surfaces.Add(surface);

		IMyCockpit cockpit = block as IMyCockpit;
		if (cockpit != null)
		{
			for (int c = 0; c < cockpit.SurfaceCount; ++c)
				surfaces.Add(cockpit.GetSurface(c));
		}

		return false;
	});


	foreach (var surface in surfaces)
	{
		surface.WriteText("", false);
		surface.Script = "";
		surface.ContentType = ContentType.SCRIPT;
		surface.TextPadding = 0f;
		surface.Font = "Debug";
		surface.FontColor = Color.White;
		surface.FontSize = 1f;
		surface.Alignment = TextAlignment.CENTER;
		surface.ScriptBackgroundColor = Color.Black;
		surface.ScriptForegroundColor = Color.White;

		float fScale = Math.Min(surface.TextureSize.X, surface.TextureSize.Y) / 512f;

		var texSize = surface.TextureSize;
		var lcdSize = surface.SurfaceSize;
		var offset = (texSize - lcdSize) * 0.5f;


		var UIFontSize_ = surface.MeasureStringInPixels(new StringBuilder("M"), "Debug", 1.0f) * fScale;

		using (var frame = surface.DrawFrame())
		{
			string text = "texSize=" + texSize.X.ToString("0000.00") + ";" + texSize.Y.ToString("0000.00");
			text += "\nlcdSize=" + lcdSize.X.ToString("0000.00") + ";" + lcdSize.Y.ToString("0000.00");
			MySprite spriteText = MySprite.CreateText(text, "Debug", Color.White, fScale);
			spriteText.Position = new Vector2(lcdSize.X / 2f, (UIFontSize_.Y * 1f)) + offset;

			Vector2 blockSize = new Vector2(20f, 20f);

			MySprite spriteCenter = new MySprite(SpriteType.TEXTURE, "SquareSimple", (lcdSize / 2f) + offset, blockSize, Color.White);
			MySprite spriteTL = new MySprite(SpriteType.TEXTURE, "SquareSimple", (blockSize / 2f) + offset, blockSize, Color.Red);
			MySprite spriteTR = new MySprite(SpriteType.TEXTURE, "SquareSimple", new Vector2(lcdSize.X - blockSize.X / 2f, blockSize.Y / 2f) + offset, blockSize, Color.Green);
			MySprite spriteBL = new MySprite(SpriteType.TEXTURE, "SquareSimple", new Vector2(blockSize.X / 2f, lcdSize.Y - blockSize.Y / 2f) + offset, blockSize, Color.Blue);
			MySprite spriteBR = new MySprite(SpriteType.TEXTURE, "SquareSimple", (lcdSize - (blockSize / 2f)) + offset, blockSize, Color.Yellow);

			frame.Add(spriteText);
			frame.Add(spriteCenter);
			frame.Add(spriteTL);
			frame.Add(spriteTR);
			frame.Add(spriteBL);
			frame.Add(spriteBR);
		}
	}
}
```