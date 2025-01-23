## DFG-Viewer

Website https://dfg-viewer.de/
Metadata Profiles https://dfg-viewer.de/metadaten
METS-application profile https://dfg-viewer.de/fileadmin/groups/dfgviewer/METS-Anwendungsprofil_2.3.1.pdf

## Development

## Repositories

### TYPO3 Extensions 
* DFG-Viewer https://github.com/slub/dfg-viewer
 * Documentation https://slub.github.io/dfg-viewer/
* Kitodo.Presentation https://github.com/kitodo/kitodo-presentation 
 * Documentation https://kitodo.github.io/kitodo-presentation/
* SLUB Digital Collections https://github.com/slub/slub_digitalcollections

### Integrations
* 3D viewer integrations for Kitodo.Presentation or DFG-Viewer https://github.com/slub/dlf-3d-viewers

## DFG 3D-Viewer test system
* Documentation https://github.com/slub/dlf-3d-viewers?tab=readme-ov-file#dfg-3d-viewer-test-system
* GitHub Workflow https://github.com/slub/dlf-3d-viewers/blob/main/.github/workflows/run-testsystem.yml
  * Atm run Docker image of repository https://github.com/markusweigelt/dfg-viewer/pkgs/container/dfg-viewer
  * PR needs to be merged https://github.com/slub/dfg-viewer/pull/323 -> adjustment on workflow needed to use that image
* Reverse Proxy https://ngrok.com/ -> Currently private account is used so changing the ngrok auth token is needed prospective
![image](https://github.com/user-attachments/assets/e396ccdc-7ef2-40a6-a435-349277c1ad2b)

## Providing DFG Viewer Docker
* PR Workflow and functionalities to provide DFG-Viewer as a Docker image and use it https://github.com/slub/dfg-viewer/pull/323
* Branch https://github.com/markusweigelt/dfg-viewer/tree/docker/
* Documentation https://github.com/markusweigelt/dfg-viewer/tree/docker/Docker
  * Usage of 3D viewer integrations https://github.com/markusweigelt/dfg-viewer/tree/docker/Docker#usage-of-3d-viewer-integrations -> Workflow of test system does the same https://github.com/slub/dlf-3d-viewers/blob/main/.github/workflows/run-testsystem.yml#L39-L49

