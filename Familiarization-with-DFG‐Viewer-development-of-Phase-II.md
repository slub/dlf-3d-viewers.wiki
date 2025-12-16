## Technologies
* TYPO3
* Composer
* DDEV
* Docker

## Repositories

### TYPO3 Extensions 
* DFG-Viewer https://github.com/slub/dfg-viewer
  * Documentation https://slub.github.io/dfg-viewer/
* Kitodo.Presentation https://github.com/kitodo/kitodo-presentation 
  * Documentation https://kitodo.github.io/kitodo-presentation/
    * Embedded 3D Viewer https://kitodo.github.io/kitodo-presentation/Developers/Embedded3DViewer.html 
* SLUB Digital Collections https://github.com/slub/slub_digitalcollections

## Development
* Base Project DDEV DFG-Viewer https://github.com/slub/ddev-dfgviewer
  * Branch TYPO3 11 and TYPO3 12 https://github.com/slub/ddev-dfgviewer/tree/update-and-adjustments
  * Documentation https://github.com/slub/ddev-dfgviewer/tree/update-and-adjustments?tab=readme-ov-file#ddev-for-dfg-viewer
* DFG-Viewer Development https://github.com/slub/dfg-viewer/blob/master/DEVELOPMENT.md

### Integrations
* 3D viewer integrations for Kitodo.Presentation or DFG-Viewer https://github.com/slub/dlf-3d-viewers

## Dockerization of DFG Viewer
* GitHub workflow https://github.com/slub/dfg-viewer/blob/master/.github/workflows/build-test-publish.yml to build image after something is pushed into the master branch, tiny test of image, provide image to GitHub Container Repository https://github.com/slub/dfg-viewer/pkgs/container/dfg-viewer
<img width="1319" alt="image" src="https://github.com/user-attachments/assets/43064eb5-7b58-42fb-b0f7-050e03a446c6" />

* Implementation and Documentation https://github.com/slub/dfg-viewer/tree/master/Docker
  * Usage of 3D viewer integrations https://github.com/slub/dfg-viewer/tree/master/Docker#usage-of-3d-viewer-integrations -> Workflow of test system does the same https://github.com/slub/dlf-3d-viewers/blob/main/.github/workflows/run-testsystem.yml#L39-L49

## Validation
* Main Validation functionalities you will find in the [Kitodo.Presentation extension](https://github.com/kitodo/kitodo-presentation)
  * Documentation https://kitodo.github.io/kitodo-presentation/Developers/Validation.html
  * Validation classes https://github.com/kitodo/kitodo-presentation/tree/main/Classes/Validation
    * Tests https://github.com/kitodo/kitodo-presentation/tree/main/Tests/Unit/Validation
    * Documentation https://kitodo.github.io/kitodo-presentation/Developers/Validation.html#validators
  * DOMDocumentValidation Middleware https://github.com/kitodo/kitodo-presentation/blob/main/Classes/Middleware/DOMDocumentValidation.php
    * Documentation https://kitodo.github.io/kitodo-presentation/Developers/Validation.html#domdocumentvalidation-middleware
  * ValidationForm plugin https://kitodo.github.io/kitodo-presentation/Plugins/Index.html#validation-form
    * Implementation beside the small template to render the form and the css (using less located in DFG-Viewer extension) is the JavaScript code https://github.com/kitodo/kitodo-presentation/blob/main/Resources/Public/JavaScript/ValidationForm/ValidationForm.js

* Typoscript configuration and the DFG-Viewer specific implementations/validators you will find in the [DFG-Viewer extension](https://github.com/slub/dfg-viewer)
  * Configuration of DOMDocumentValidation for the DFG-Viewer in settings of `dlf` Plugin using the TypoScript https://github.com/slub/dfg-viewer/blob/master/Configuration/TypoScript/Plugins/kitodo.typoscript   
  * DFG-Viewer specific implementations/validators
    * Validation classes https://github.com/slub/dfg-viewer/tree/master/Classes/Validation
      * METS Application Profile 
        * Unreleased document for METS Application Profile 2.4 https://3dtest.dfg-viewer.de/fileadmin/groups/dfgviewer/METS_application_profile_2.4.pdf
        * Validation implementation https://github.com/slub/dfg-viewer/tree/master/Classes/Validation/Mets
      * MODS Application Profile
        * Unreleased document for MODS Application Profile 2.4 https://3dtest.dfg-viewer.de/fileadmin/groups/dfgviewer/MODS_application_profile_2.4.pdf      
        * Validation implementation https://github.com/slub/dfg-viewer/tree/master/Classes/Validation/Mods
    * Tests of validation classes https://github.com/slub/dfg-viewer/tree/master/Tests/Unit/Validation

* Testing the validation form and the DOMDocumentValidation https://3dtest.dfg-viewer.de/validator

## Testsystem

Currently, we mainly work with 3dtest.dfg-viewer.de which is managed by the SLUB and is located behind their VPN.

> **Note:** Appropriate approvals, permissions, and access rights are required here.

### On demand DFG-Viewer test system (legacy)

Before this test system existed, we worked with an on-demand test system that ran in a GitHub Runner and was made available online via a reverse proxy.

* Documentation https://github.com/slub/dlf-3d-viewers?tab=readme-ov-file#dfg-3d-viewer-test-system
* GitHub Workflow https://github.com/slub/dlf-3d-viewers/blob/main/.github/workflows/run-testsystem.yml
* Reverse Proxy https://ngrok.com/ -> Currently private account is used so changing the ngrok auth token under "Secrets and variables" is needed prospective
![image](https://github.com/user-attachments/assets/e396ccdc-7ef2-40a6-a435-349277c1ad2b)
