# Soft Body for Community Shaders 2.2.3

Adds the renderer side of Soft Body Physics to the official Community Shaders 2.2.3, so Twisted Shaders is not needed.
Unofficial: please don't send bug reports about it to the Community Shaders team or to TwistedModding.

## Build
1. Create a new empty **public** GitHub repository.
2. Add both files, keeping their paths: `softbody-community-shaders-2.2.3.patch` and `.github/workflows/build.yml`.
3. Open the Actions tab. The build starts when the files are committed.
4. When it finishes, download `SoftBody-CommunityShaders-2.2.3-patch` at the bottom of the run page.

## Install
1. Disable Twisted Shaders.
2. Install Community Shaders 2.2.3 (exactly that version) and its other requirements.
3. Install the built zip as a separate mod that overwrites Community Shaders.
4. Clear the Community Shaders shader cache.
5. Keep Soft Body Physics and Skyrim Runtime Extender enabled.
6. In game: F11 > Mods > Soft body > General should say "Renderer: connected".

If a problem appears, disable the patch mod and clear the shader cache again to return to stock.

## Credits and licence
Soft Body is by TwistedModding, from Twisted Shaders. Community Shaders is by the Community Shaders team.
GPL-3.0 with the Community Shaders exceptions. If you share the built DLL, share this source with it.
