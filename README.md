# Vertical Canvas for OBS Studio

Plugin for [OBS Studio](https://github.com/obsproject/obs-studio) to add vertical canvas by [Restream](http://restream.io/)

# Support

For support, please visit our [Help Center](https://support.restream.io/)

# Build

## Linux: OBS Studio 33 Flatpak

Build a per-user plugin archive with the OBS Flatpak's own Qt, libobs and
frontend API. Use a checkout in your home directory. Install Flatpak and
configure [Flathub](https://flathub.org/setup) first.

```sh
flatpak install flathub com.obsproject.Studio  # if not already installed
flatpak install flathub "$(flatpak info --show-sdk com.obsproject.Studio)"
./build-aux/build-flatpak
archive="$PWD/build/flatpak/vertical-canvas-flatpak-$(flatpak --default-arch).tar.gz"
```

The **Build Linux plugin for OBS Flatpak** workflow also builds this archive
on manual dispatch. Extract the GitHub artifact ZIP first. The `.tar.gz` is
for the OBS Flatpak, not a system package. Rebuild after changing OBS runtime
branches; the in-plugin installer only supports Windows and macOS.

### Try it with a separate configuration

Restream and Aitum Vertical have the same `vertical-canvas` module name.
Use the test launcher before switching. It starts the installed OBS Flatpak
with its bundled plugins, skips Flatpak plugin extensions, and stores settings,
scenes and user plugins in the specified directory.

```sh
trial="$PWD/build/trial"
mkdir -p "$trial/data/obs-studio/plugins"
tar -xzf "$archive" -C "$trial/data/obs-studio/plugins"
./build-aux/run-flatpak "$trial"
```

Look for **Restream Vertical** under Docks and `[Vertical Plugin] loaded version`
in the OBS log. Set your test recording directory in OBS. For Enhanced
Broadcasting, select **Restream Vertical** as the additional canvas; OBS handles
both orientations. For separate outputs, turn off Enhanced Broadcasting and
enable vertical autostart in the dock before starting the main Restream stream.

### Switch your regular OBS installation

**Back up first.** Restream renames an existing Aitum Vertical canvas. If both
canvas names already exist, it removes the Aitum canvas and its scenes. Check
each collection and resolve that conflict on a copy before switching. Do not
load both plugins together.

1. Close OBS. Back up both `config/obs-studio` and `data/obs-studio` under
   `~/.var/app/com.obsproject.Studio/`, including profiles and plugin settings.
2. Remove the Aitum Vertical extension with
   `flatpak uninstall com.obsproject.Studio.Plugin.VerticalCanvas` if installed.
   Move any manually installed `vertical-canvas` directories out of both
   `config/obs-studio/plugins` and `data/obs-studio/plugins`.
3. Install the archive and start OBS normally:

   ```sh
   plugins="$HOME/.var/app/com.obsproject.Studio/data/obs-studio/plugins"
   mkdir -p "$plugins"
   tar -xzf "$archive" -C "$plugins"
   flatpak run com.obsproject.Studio
   ```

To roll back, close OBS, move the newly installed `vertical-canvas` directory
out of the plugin path, restore both backed-up directories, and reinstall
`com.obsproject.Studio.Plugin.VerticalCanvas` from Flathub if previously used.

## Other builds

- In-tree build
    - Build OBS Studio: https://obsproject.com/wiki/Install-Instructions
    - Check out this repository to UI/frontend-plugins/vertical-canvas
    - Add `add_subdirectory(vertical-canvas)` to UI/frontend-plugins/CMakeLists.txt
    - Rebuild OBS Studio
- Stand-alone build
    - Verify that you have development files for OBS
    - Check out this repository and run `cmake -S . -B build -DBUILD_OUT_OF_TREE=On && cmake --build build`

