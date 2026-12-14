# Alternate Face Loop Selector for Blender

Quickly select alternating face loops (horizontal or vertical) within Blender's Mesh Edit Mode, streamlining your workflow by automating repetitive selections.

---

## Overview

This Blender addon simplifies selecting alternating face loops by intelligently analysing your mesh's topology. Save time and improve your workflow efficiency when working with complex mesh selections.

---

## Features

* **Easy Alternating Selections:** Quickly select every other face loop.
* **Configurable Settings:** Customise skip count and iteration depth.
* **Debug Mode:** Optional detailed output for troubleshooting.

---

## Installation

Requires Blender 4.2 or newer. Install a built extension ZIP as-is; do not
extract it or install `__init__.py` by itself. In Blender, open **Edit →
Preferences → Get Extensions**, open the top-right menu, then choose
**Install from Disk** and select the ZIP.

To build the ZIP from this repository, run this in the repository root:

```sh
mkdir -p dist
blender --command extension build --source-dir . --output-dir dist
blender --command extension validate dist/alternate_face_loops_selector-1.0.0.zip
```

## Usage

* Enter **Edit Mode** on a mesh object and ensure **Face Select** mode is active.
* Select an initial face (or faces) to define your starting loop.
* Open the **Sidebar** (`N`) and navigate to the **Select** panel.
* Click  **"Select Alternate Face Loops"** .
* Adjust the settings in the operator panel to refine your selection.
* Alternatively, you can use the **Control+F** menu in Edit Mode to quickly access the operator.

---

## Parameters

* **Skip Count:** Number of loops to skip between selected loops.
* **Repeat:** Maximum iterations for the selection process.
* **Debug Mode:** Toggle detailed output for debugging purposes.

---

## Compatibility

Packaged for Blender 4.2+. The extension package was tested in Blender 4.3.2. Regular quad strips are the best starting point; the selector may miss loops or return an irregular selection on ambiguous inputs.

---

## License

Distributed under the [GPL-3.0-or-later](https://spdx.org/licenses/GPL-3.0-or-later.html) License.

---

## Contributing

Suggestions and improvements are welcome. Please open an issue or submit a pull request.

---

*Happy Blending!*
