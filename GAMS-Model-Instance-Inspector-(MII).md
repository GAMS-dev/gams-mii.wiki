![image](https://github.com/user-attachments/assets/770992a1-bc74-4495-94f7-eb45d3dd25dd)

## How To Get Started

Before the MII is downloaded and installed please make sure that GAMS is installed. Details on how to install GAMS can be found on the [download page](https://www.gams.com/download/). Please make sure that the `PATH` variable is set during the GAMS installation. If this is not done on your system you have to copy the MII to the GAMS system directory. Details on adding GAMS to the path can be found in the [GAMS documentation](https://www.gams.com/latest/docs/UG_MAIN.html#UG_INSTALL).

When GAMS has been successfully installed the MII needs to be downloaded. All the MII releases can be found on [GitHub](https://github.com/GAMS-dev/gams-mii/releases), but the recommendation is that the latest version is used.

Now the MII needs to be installed. If you did not add GAMS to the `PATH` please copy/move the MII to the GAMS system directory; otherwise our recommendations are

- **Windows**
  - Extract the archive, e.g. `GAMS_MII-0.4.9-x86_64.zip`
  - Move the MII directory to your prefered location.
  - Navigate into the directory and run the `mii.exe`
- **Linux**
  - Move the AppImage (`GAMS_MII-0.4.9-x86_64.AppImage`) to your prefered location
  - Make the AppImage executable: `chmod +x GAMS_MII-0.4.9-x86_64.AppImage`
  - Run the MII: `./GAMS_MII-0.4.9-x86_64.AppImage`
- **macOS x86 (Intel)**
  - Open the dmg, e.g. `GAMS_MII-0.4.9-x86_64.dmg`
  - Run the MII by double clicking on the MII icon
- **macOS M (ARM)**
  - Open the dmg, e.g. `GAMS_MII-0.4.9-arm_64.dmg`
  - Run the MII by double clicking on the MII icon

## Load a model

There are two ways to use the MII to inspect a model instance:

1. Select the `.gms` file to execute in the MII and hit the `Run` button.
   - This will run the selected `.gms` file with some required command line parameter and the data of the **last** model instance in that file will be openend for inspection.
2. Select `gamscntr.dat` from a [scratch directory](https://www.gams.com/latest/docs/UG_GamsCall.html#GAMSAOscrdir) of a model that was executed already and hit the `Run` button.
   - This does not run the model again but just opens the given data for inspection.
   - The easiest way to generate such a scratch directory is to execute a `.gms` file with the command line parameter [MIIMode](https://www.gams.com/latest/docs/UG_GamsCall.html#GAMSAOmiimode).



Load a gms or scratch directory.

cmd parameters

The process log gives information about the gams run. It informs about the successful completetion or any issue which might occur when running a model or loading a scratch directory.

support single and multi mode

## Utilizing the Search

Searching the header... searching data yet to be implemented. can use a plain search term or a regular expression, if the later is the case the `Regular Expression` checkbox has to be checked.

## Utilizing the Filter Dialog

usable with any view. will only modify the currently selected view.

## Predefined Views

All the `Predefined Views` are sticky and can be saved (cloned). These saved views can also be modified without affecting the view the are cloned from. This way you can get multiple `postopt` views, showing you different sets of information. Also `postopt` is not a report... it is a view you can configure. Any view shows a specific type of information.

### Blockpic views

Gives overview about model.

Can be used to show a specific symbol combination via the context menu. a new view will be created. this new symbol view can be further modified by using the filter dialog.

### Postopt view

> * [ ] Rows and Columns in `postopt` by default are all deselected. I would suggest that they all be selected so that if the user is still exploring the tool they can get some output. However, when they are all deselected there is no output.

This is by design and there is a text that informs the user to configure the view.

The reason for this approach is that the view generation will take some time for large models and the amount of information is too much for the user. The user should select specific symbols and attributes he is interested in.

## Custom Views

Any predefined view can be saved, which is like a clone. Afterwards the view can stay as is or further customized using the Filter Dialog. Also custom views can be saved, which will create anther custom view.


