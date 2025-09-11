In most cases, the only way to save on space in SPL files, is by messing with the textures. This page outlines some methods of reducing file size (and by extension VRAM usage ingame)

## Texture Format
The most straight forward way to reduce the size of a texture is to simply use a different format for it. NitroEFX will display an estimate of how large your texture will be once imported (shown below)

<img width="352" height="551" alt="image" src="https://github.com/user-attachments/assets/282db854-8892-45f8-80b9-0f148069b0ad" />

Formats such as Palette4 or Palette16 will take less space than A3I5 or Direct. Obviously this isn't possible for all textures. If you need translucency you are automatically restricted to either A3I5 or A5I3. But for textures with only transparency, switching between the different palette formats may be of use.

Sometimes the colors in your texture might be very similar to each other and you don't mind them being bunched together, in which case you can either change your texture accordingly yourself or let NitroEFX handle it via quantization. (This happens automatically when you switch to a format that has less available colors than are present in your texture)

## Tiling
In case your texture is symmetrical on either axis (or both), you can simply only include one side (or one corner) of the texture and enable the texture repeat and flip options on the relevant axes. One such example is the texture below:

<img width="64" height="64" alt="texture_3" src="https://github.com/user-attachments/assets/86744b0d-085d-433a-99a1-7119c29f89d5" />

With the appropriate settings, this texture can then be assembled as follows:

<img width="191" height="174" alt="image" src="https://github.com/user-attachments/assets/5ef05aef-4110-4d51-b1a6-67d0d940f7de" />

To achieve this, both the `Repeat` and `Flip` properties of the texture have to be set to `ST`:

<img width="435" height="150" alt="image" src="https://github.com/user-attachments/assets/fcff101b-5227-4705-86a3-1517cfa78336" />

Additionally, the particles using this texture need to have their texture tiling set to 2:

<img width="554" height="109" alt="image" src="https://github.com/user-attachments/assets/ab18f193-7c47-4402-ab3d-c4e70e4727cc" />

## Shared Textures
If you need the same texture multiple times but with different parameters (i.e. repeat/flip), use shared textures instead. That way the texture data itself is only stored once and referenced by each texture that needs it.

Example shared texture usage:

<img width="378" height="329" alt="image" src="https://github.com/user-attachments/assets/b3eb5f58-0647-4a40-8e92-9384ee167460" />





