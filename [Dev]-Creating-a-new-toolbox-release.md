# Instructions for creating a new release of the IFDIFF toolbox

## Packaging the toolbox
The general instructions are taken from the [MATLAB documentation for creating and sharing toolboxes](https://www.mathworks.com/help/matlab/matlab_prog/create-and-share-custom-matlab-toolboxes.html) with some additional details specific to the IFDIFF project. If you feel lost at any step of the instructions, consider checking the MATLAB documentation.

### Before MATLAB R2025a
1. Open the version of the repository that you want to package in MATLAB.
2. Open the `toolboxPackaging.prj` file located in the root directory of the repository. A new window containing the MATLAB Toolbox Packager application should open.
3. Update the version number field. Make sure to use [**Semantic Versioning**](https://semver.org/)!
4. (Optional) If necessary, you may also adjust the other attributes (e.g. toolbox name, image, author, compatible releases, etc.) as long as you know what you are doing. In particular, make sure that the section "Toolbox Files and Folders" includes all files and folders that are required to be part of the toolbox (and only those)!
5. Once you have confirmed that all attributes are set correctly, you may press the "Package" button in the toolstrip at the top. A dialog window should appear showing that the toolbox was packaged successfully.
6. You should now see a file which has the name of the toolbox followed by an `.mltbx` extension in the current folder. If you cannot find the file, then press the "Open output folder" which is part of the dialog window that appears in step 5.
7. If the file name contains characters which may cause issues when uploaded to GitHub, consider changing the name of the file (e.g. replace white spaces by underscores: "IFDIFF Toolbox.mltbx" -> "IFDIFF_Toolbox.mltbx").

### After MATLAB R2025a
Starting in MATLAB R2025a, toolboxes are packaged by creating a "Package Toolbox" task in a MATLAB project. See the [MATLAB documentation for creating and sharing toolboxes](https://www.mathworks.com/help/matlab/matlab_prog/create-and-share-custom-matlab-toolboxes.html) for details. Nevertheless, you should still read the previous section about the [instructions for MATLAB versions prior to R2025a](#before-matlab-r2025a), since some advice contained there applies in general.

## Publishing the toolbox as a release on GitHub
1. Open the IFDIFF GitHub repository and navigate to the [releases tab](https://github.com/andreassommer/ifdiff/releases). You should see a list of all previouses releases.
2. Press the "Draft a new release button".
3. Create a new tag. As the target, select a commit that contains the same state of the repository that was used to create the toolbox file in the [section on packaging a toolbox](#packaging-the-toolbox) (in most cases this will just be the public branch). As the name of the version input the letter "v" followed by the semantic version number that was entered as the version of the toolbox (e.g. if the toolbox version is 2.1.5, enter v2.1.5 as the name of the tag).
4. Enter the title of the release as "IFDIFF Toolbox" followed by a space and the name of the tag (e.g. if the tag name is v2.1.5, enter "IFDIFF Toolbox v2.1.5" as the name of the release).
5. In the release notes, describe the changes that have been made since the last release using bullet points. Only use the automatically generated release notes taken from the commit history as a last resort.
6. Upload the toolbox file as an attached binary file.
7. Check the "Set as the latest release" checkbox. Do not check the "Create a discussion for this release" checkbox.
8. Finally, press the "Publish release" button at the bottom.
