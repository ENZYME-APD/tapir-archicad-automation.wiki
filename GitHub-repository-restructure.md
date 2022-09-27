The plan is to merge the `archicad-api` and the `archicad-api-dev` repositories, so we will have only one. We will keep the repository currently called `archicad-api` and rename it to something that explains better the content.

Proposed name: **tapir-archicad-automation**.

### Folder structure of the final repository

New folders:
- `archicad_addon`: Source code of the Tapir Additional JSON Commands Archicad Add-On.
- `python-package`: Source code of the python package that can communicate with Archicad.
- `grasshopper-plugin`:
  - At the end of the day it should contain the source code of the Grasshopper plugin that utilizes the functionalities of the two above.
  - Now I would put here the binary Grasshopper nodes (the content of the `ARCHICAD-API` and the `scripts` folder, and the `api.zip` file).
- `docs`: it has to go by this name, so GitHub will automatically publish it. Subfolders can be created with the same naming as above.

Existing folders:
- `AdditionalCommand`: Binaries for the original Archicad Add-On. Can be deleted.
- `ARCHICAD_API`: Move to the `grasshopper-plugin` folder.
- `Examples`: ???
- `scripts`: Move to the `grasshopper-plugin` folder.
- `LICENSE`: keep it as it is.
- `README.md`: update with the new structure.
- `api.zip`: Move to the `grasshopper-plugin` folder.

### Steps to change:
- ✔️ Move the Add-On code from `archicad-api-dev` to `archicad-api`. → [@kovacsv](https://github.com/kovacsv)
- ✔️ Move the Grasshopper plugin binaries to the `grasshopper-plugin` folder. → [@kovacsv](https://github.com/kovacsv)
- ✔️ Update `README.md` according to the new structure (fix all file links).
- Move all issues from the `archicad-api-dev` to `archicad-api`.
- ✔️ Rename the repository to the new name, and fix all website and other links. → [@JBENEITEZ](https://github.com/JBENEITEZ)