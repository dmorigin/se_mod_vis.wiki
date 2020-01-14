Wenn man mit dem VIS mit absoluten statt relativen Koordinaten arbeiten möchte, ist es nötig zu wissen wie groß verschiedene Bildschirme sind. Daher gibt es hier ein paar Bildschirme die häufig verwendet werden, mit deren Größen. Die Angabe erfolgt jeweils der Sichtgröße, nicht der Texturgröße. Denn einige Bildschirme zeigen lediglich einen Ausschnitt der jeweiligen Textur.

Die Angaben erfolgen in Pixeln mit den Koordinaten: x,y
* Text Panel: 512x307
* LCd Panel: 512x512
* Wide LCD Panel: 1024x512
* Transparent LCD: 512x512
* Control Station: 512x307
* Flight Seat: 512x113
* All Cornder LCD'S: 512x512

**Hinweis:**
Der Flugsitz ist eher klein in der Skalierung und ist nicht 100% korrekt ausgerichtet. Die Texturgröße ist 512x128. Jedoch ist die Höhe des Sichtbereiches exakt 113 Pixel hoch.

**Hinweis**
Alle Corner LCD's sind falsch gesetzt. Als Größe wird 512x512 angegeben. Dies ist jedoch komplett Falsch. Die Breite ist zwar mit 512 OK, jedoch passt die Höhenangabe überhaupt nicht. Hier kann nicht mit relativen Angaben gearbeitet werden. Da die Darstellung sonst komplett falsch ist. Derartige Fehler können auch bei Bildschirmen aus Mod Packs auftreten.

## Code

Um sich die Textur- und Sichtgröße in Pixeln ausgeben zu lassen, kann man folgenden Code verwenden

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