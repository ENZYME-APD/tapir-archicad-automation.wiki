The plan is to merge the `archicad-api` and the `archicad-api-dev` repositories, so we will have only one. We will keep the repository currently called `archicad-api` and rename it to something that explains better the content.

Proposed name: **tapir-archicad-automation**.

### Folder structure of the final repository

New folders:
- `archicad_addon`: Source code of the Tapir Additional JSON Commands Archicad Add-On.
- `python-package`: Source code of the python package that can communicate with Archicad.
- `grasshopper-plugin`: Source code of the Grasshopper plugin that utilizes the functionalities of the two above.
- `docs`: it has to go by this name, so GitHub will automatically publish it. Subfolders can be created with the same naming as above.

Existing folders:
- `AdditionalCommand`: Binaries for the original Archicad Add-On. Can be deleted.
- `ARCHICAD_API`: TODO
- `Examples`: TODO
- `scripts`: TODO
- `LICENSE`: keep it as it is.
- `README.md`: update with the new structure.
- `api.zip`: TODO
