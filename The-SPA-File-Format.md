SPA files are divided up into a header, resource section, and a texture section.

The resource section contains the actual particle information. A resource section can contain 0 or more resources (also known as emitters).
The texture section contains... textures. A single texture can be referenced by multiple resources.

If you're interested in the underlying binary representation of .spa files, check out the [010 Editor Template](https://github.com/Fexty12573/nitroefx/blob/master/data/spa.bt) for it.