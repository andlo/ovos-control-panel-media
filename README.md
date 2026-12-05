# <img src='icon.png' card_color='#558B2F' width='50' height='50' style='vertical-align:bottom'/> ovos-control-panel-media

The Media page for
[ovos-control-panel](https://github.com/OpenVoiceOS/ovos-control-panel): what
the device is playing, play and pause, the queue, shuffle and repeat, seeking,
the volume, the other matches for what you asked for, and the songs you have
liked.

It is a **panel extension**: a page for the panel, nothing more. It was one of
the panel's own pages up to 0.0.1a85; it left so that a device that plays no
media (a reception desk, a phone line) does not carry it. Install it beside the
panel where the device plays media:

```
pip install --pre ovos-control-panel-media
```

(`--pre`, as for the panel itself.) Then restart the panel. It works with
`ovos-media` and with the older `ovos-plugin-common-play`: both answer the
`ovos.common_play.*` messages it uses.

## The page

The Media page shows what the device is playing and lets you control it. You can
play or pause, skip to the next or previous track, stop playback, and set the
volume.

![The Media panel on a wide screen](docs/img/media-wide.png)
![The Media panel on a phone](docs/img/media-mobile.png)

## What you need

The device must run a media service. This is either `ovos-media` or the older
common-play plugin. If no media service answers, the page tells you so and hides
the controls.

## Now playing

The card at the top shows the current track. It shows the title, the artist, and
the cover art when the skill provides them. It also shows the state: playing,
paused, or stopped.

The page does not update on its own. Select **Refresh** to read the current track
again.

## Controls

- **Previous** and **Next** move through the playlist.
- **Play / Pause** starts or holds playback.
- **Stop** ends playback.

## Volume

Move the slider to set the volume from 0 to 100. Select **Mute** to silence the
device, and **Unmute** to restore the sound.

## Your own media

The page has a card for your own songs and films when the device searches
local files. Choose a folder and one or more files, and they are put where
they are found; then ask for one by name. Two things search local files, and
the card works with the one installed:

- **[ovos-media-provider-local](https://github.com/OpenVoiceOS/ovos-media-provider-local)**,
  the MediaProvider OVOS is moving to. The folders are its `paths` setting
  (`~/Music` and `~/Videos` unless it is set), read where the OCP pipeline
  reads it: `media_providers.local`, in `intents.ovos-ocp-pipeline-plugin`
  when that has a `media_providers` of its own. It takes sound and films in
  every folder, finds files in subfolders too, and reads its folders again at
  every search.
- **[ovos-skill-local-media](https://github.com/OpenVoiceOS/ovos-skill-local-media)**,
  the OCP skill still in the OVOS releases. The folders are its categories
  under `~/OCPMedia` (or its `media_path` setting): Music, Podcasts,
  Audiobooks and the other sound folders take sound; Films, Series and the
  other film folders take films too. The skill is asked to read its folders
  again after each change.

With both installed, the provider is used.

- The largest file is the panel's own setting, on the **Control panel** page
  under **Uploads**: 1024 MB unless it is set. A device that is never meant to
  hold films can take less.
- A file goes in parts of 8 MB, so a large one never sits in memory, and a
  file with the same name that is already there is left as it is.
- The card lists the files in each folder and deletes one when you ask.
  Everything on it needs the token.

The panel and the assistant have to run on the same machine.

## Development

```
pip install --pre -e ".[test]"
pytest -q tests
```

See the panel's
[docs/pages.md](https://github.com/OpenVoiceOS/ovos-control-panel/blob/dev/docs/pages.md#panel-extensions)
for how an extension is found.

## Category

**Music & Audio**

## Tags

#controlpanel #media #ocp #music #volume

## License

Apache-2.0. Maintained by Andreas Lorensen.
