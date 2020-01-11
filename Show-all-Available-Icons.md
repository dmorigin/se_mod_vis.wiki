SE provides various icons by default. They are available via the Sprite Engine and can be displayed in VIS as Graphic [Icons](https://github.com/dmorigin/se_mod_vis/wiki/Graphic-Icon). Which ones are available can be displayed with some code.

```csharp
IMyTextSurface surface_ = null;
public void setupSurface(IMyTextSurface surface)
{
	surface_ = surface;
	surface_.WriteText("");
	surface_.Script = "";
	surface_.ContentType = ContentType.SCRIPT;
	surface_.Font = "DEBUG";
	surface_.FontSize = 1f;
	surface_.TextPadding = 0f;

	surface_.BackgroundColor = Color.Black;
	surface_.ScriptBackgroundColor = Color.Black;
}


public Program()
{
	Runtime.UpdateFrequency = UpdateFrequency.Update100;
	setupSurface(Me.GetSurface(0));
}

public void Save()
{
}


int index = 0;
string list = "";
public void Main(string argument, UpdateType updateSource)
{
	List<string> sprites = new List<string>();
	surface_.GetSprites(sprites);

	using (MySpriteDrawFrame frame = surface_.DrawFrame())
	{
		string sprite = sprites[index++];

		list += $"Sprite:{sprite}\n";

		MySprite texName = MySprite.CreateText(sprite, "debug", Color.White, 0.8f, TextAlignment.CENTER);
		texName.Position = ((surface_.TextureSize - surface_.SurfaceSize) * 0.5f) + new Vector2(surface_.TextureSize.X * 0.5f, 12f);
		frame.Add(texName);


		MySprite texture = MySprite.CreateSprite(sprite, surface_.TextureSize * 0.5f, surface_.TextureSize * 0.4f);
		texture.Color = Color.Aquamarine;
		frame.Add(texture);
	}

	if (index >= sprites.Count) {
		index = 0;
		Me.CustomData = list;
		list = "";
	}
}
```
