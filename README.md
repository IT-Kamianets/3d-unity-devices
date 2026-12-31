# 3d-unity-devices

Devices that people use inside a 3D world, so that a game can show information where a real person would look for it: on a tablet on the wall, on a till, on a phone or on a watch.

### Install

In Unity open Window > Package Manager > + > Add package from git URL and enter the URL with the version tag:

```text
https://github.com/IT-Kamianets/3d-unity-devices.git#v<version>
```

or add it to `Packages/manifest.json` of the game (pin a tag, never a branch):

```json
{
  "dependencies": {
    "com.itkamianets.3d-unity-devices": "https://github.com/IT-Kamianets/3d-unity-devices.git#v0.1.0"
  }
}
```

The versions are listed on the [releases page](https://github.com/IT-Kamianets/3d-unity-devices/releases) with their changelog. Unity needs 6000.7 or newer.

### Logic

- `MountedScreen`: a dark body with a world space canvas on its front. `Create` makes it, `Put` turns it to the reader, `PlaceFor` finds the wall in front of somebody, or a place in the air for a screen that hangs from the ceiling.
- `HeldDevice`: the motion of a phone or a watch. `Notice(seconds)` buzzes and brings it up, `Keep` holds it there, `Up` (0 to 1) and `Shake` move what the game draws.
- `Bearing`: how far to turn and how far to walk from a person to a place, for an arrow on a watch.

The package draws no words, colours or programs: the game does.

### Status

Used by Coffee Shop Business Simulator.
