# GripTruck Examples

Examples for [GripTruck](https://github.com/belisoful/GripTruck), the common tools of the Grip plug-in libraries. GripTruck knows no plug-in host, so each example is a small program that runs by itself, or a kernel that runs on every GPU backend.

**Status:** no examples yet. GripTruck has no tools yet either. Its [plan](https://github.com/belisoful/GripTruck/blob/main/Docs/Plan.md) says which come first and why.

## Planned

| Example | Shows |
| --- | --- |
| `one-kernel` | One Slang kernel on every backend of the machine, with an image for each and a table of the differences and times |
| `native-kernel` | A Slang kernel beside a native Metal, CUDA, or OpenCL one, and the check that they agree |
| `own-backend` | A small backend written outside GripTruck, run through its conformance suite |
| `image-tool` | A command that reads, converts, compresses, and compares images |
| `value-gallery` | Curves, gradients, histograms, and paths drawn as images |
| `editor-window` | Each editor in a window, on macOS and Windows |
| `text-and-fonts` | The font list, and text as an image on each system |
| `particles` | A simulation that gives the same frames on every machine |
| `presets-and-channel` | A preset file read and written, and two programs that talk through the companion channel |
| `license-check` | The built-in trial and file providers |
| `tiny-plugin` | Two loadable libraries with different GripTruck versions in one process |

`one-kernel` comes first. An example whose tool does not come to GripTruck is left out.

## Effects

Examples that are effects are in [FxGrip-Examples](https://github.com/belisoful/FxGrip-Examples) for Final Cut Pro and Motion, and in [AEGrip-Examples](https://github.com/belisoful/AEGrip-Examples) for After Effects and Premiere Pro.

## License

MIT. See [LICENSE](LICENSE).
