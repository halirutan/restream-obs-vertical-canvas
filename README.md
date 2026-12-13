# Restream Vertical for OBS Studio

Plugin for [OBS Studio](https://github.com/obsproject/obs-studio) to add a vertical canvas by [Restream](https://restream.io/).
Based on [Aitum Vertical](https://github.com/Aitum/obs-vertical-canvas) by Aitum, Exeldro and contributors.

## Upgrading and copying scenes

Restream Vertical now installs as `restream-vertical`, with its own settings,
docks and hotkeys. You can keep the original upstream plugin installed.
If you installed an **older Restream build** under the name `vertical-canvas`,
back up your configuration and remove that build before starting OBS with the
new one. The old name alone does not identify which plugin you have.

Existing **Restream Vertical** canvases are reused. Other canvases and their
scenes are left in place. To copy a layout, right-click the **Restream Vertical
Scenes** list, choose **Copy scene from another canvas**, select a scene and
enter a name. As with OBS's Duplicate command, the copy has its own layout but
references the same inputs. Changes to input properties affect both scenes.

Reconfigure settings, linked scenes and shortcuts in the new docks. For
automation, use WebSocket vendor `restream-vertical`, procedure prefix
`restream_vertical_` and hotkey prefix `RestreamVerticalDock` (for example
`RestreamVerticalDockSaveBacktrack`). The plugin does not register old aliases.

# Support

For support, please visit our [Help Center](https://support.restream.io/)

# Build

## GitHub Actions

[Build and check plugins](https://github.com/halirutan/restream-obs-vertical-canvas/actions/workflows/ci.yaml) runs on pushes and
pull requests to `main`. Open a run and download the artifact for your OBS
installation. Extract the outer GitHub ZIP first.

| OBS installation | Artifact |
| --- | --- |
| Windows x64 | Installer and ZIP archives |
| macOS (Apple silicon or Intel) | Universal `.pkg` |
| Native Ubuntu 24.04 or 26.04 x86-64 (OBS Project PPA) | `.deb` for the matching Ubuntu release |
| Flathub OBS x86-64 on Linux | `restream-vertical-flatpak-x86_64.tar.gz` |

These are unsigned development builds. CI checks compilation and packaging;
it does not run OBS or stream. On Windows and macOS, the in-plugin updater
points to Restream's official builds. Use this fork's artifacts for upgrades
to keep the separate plugin identity.

## Linux: OBS Studio 33 Flatpak

Build a per-user plugin archive with the OBS Flatpak's own Qt, libobs and
frontend API. Use a checkout in your home directory. Install Flatpak and
configure [Flathub](https://flathub.org/setup) first.

```sh
flatpak install flathub com.obsproject.Studio  # if not already installed
flatpak install flathub "$(flatpak info --show-sdk com.obsproject.Studio)"
./build-aux/build-flatpak
archive="$PWD/build/flatpak/restream-vertical-flatpak-$(flatpak --default-arch).tar.gz"
```

The **Build Linux plugin for OBS Flatpak** workflow can also be run manually.
The `.tar.gz` is for the OBS Flatpak. Rebuild after changing OBS runtime
branches; the in-plugin installer only supports Windows and macOS.

### Try it with a separate configuration

Use a fresh directory for the test launcher. It starts the installed OBS Flatpak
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

### Install in your regular OBS Flatpak

Close OBS and back up `config/obs-studio` and `data/obs-studio` under
`~/.var/app/com.obsproject.Studio/`. Then install the archive:

```sh
plugins="$HOME/.var/app/com.obsproject.Studio/data/obs-studio/plugins"
mkdir -p "$plugins"
tar -xzf "$archive" -C "$plugins"
flatpak run com.obsproject.Studio
```

To uninstall, close OBS and move only `restream-vertical` out of the plugins
directory. Plugin settings are kept in `config/obs-studio/plugin_config/restream-vertical`.

## Other builds

- In-tree build
    - Build OBS Studio: https://obsproject.com/wiki/Install-Instructions
    - Check out this repository to UI/frontend-plugins/restream-vertical
    - Add `add_subdirectory(restream-vertical)` to UI/frontend-plugins/CMakeLists.txt
    - Rebuild OBS Studio
- Stand-alone build
    - Verify that you have development files for OBS
    - Check out this repository and run `cmake -S . -B build -DBUILD_OUT_OF_TREE=On && cmake --build build`

