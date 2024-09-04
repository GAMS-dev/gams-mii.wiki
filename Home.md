# GAMS Model Instance Inspector (MII)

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

## Loading a model instance

There are three ways to use the MII to inspect a model instance:

1. Select a `gms` file and click the `Run` button.
   - This will run the selected `gms` file with some required command line parameters and the data of the **last** model instance, located in the specified scratch directory (`scrdir`), will be opened for inspection.
   - The way to generate a scratch directory is to execute a `gms` file with the command line parameter [MIIMode](https://www.gams.com/latest/docs/UG_GamsCall.html#GAMSAOmiimode). With the `scrdir` parameter the location of the scratch directory is specified, which is required so that the MII knows where the data is located.
2. Open a model from the [GAMS Model Library](https://www.gams.com/latest/gamslib_ml/libhtml/index.html) (via `gamslib`)
   - To load and open a GAMS model from the GAMS Model library the `gamslib` checkbox has to be activated. Furthermore, the name of a model of the library has to be given, e.g. `trnsport.gms` or `copper.gms`.
   - As mentioned before the `MIIMode` and `scrdir` are required, so that the model instance can be found and displayed.
3. Select `gamscntr.dat` from a [scratch directory](https://www.gams.com/latest/docs/UG_GamsCall.html#GAMSAOscrdir) of a model that was executed already and click the `Run` button.
   - This does not run the model again but opens the given model instance for inspection.
   - When a scratch directory is opened the given command line parameters are ignored.
   - Please keep in mind that sharing scratch directories might not work. The scratch files contain absolute paths of the system the model was executed on, so if the files are moved/shared the paths may not exist and the model instance can not be loaded by the MII.

In all the cases the process log gives information about the steps involved to show the model instance. This will include information about a `gams` run, loading a model instance and other information like warnings and possible issues.

## Utilizing the Search

The MII supports searching for labels. This means the headers of the `Blockpic` views are searched. In future versions searching the data might be added as well as searching the `Postopt` view.

The search term can be plain or a regular expression. In the latter case the `Regular Expression` checkbox has to be activated. For complex regular expressions it can be useful to test them before using them. This can be done with the [regex101](https://regex101.com/) online tool.

## Utilizing the Filter Dialog

![image](https://github.com/user-attachments/assets/5e8f7a88-8cb6-4c89-a94e-71fb8a034234)

The Filter Dialog can be used to reduce or extend the displayed data. For example the `Blockpic` views are usually reduced via the dialog (to select the most valuable data) and the `Postopt` view is empty by default and the Filter Dialog is used to show data the user is interested in (otherwise too much data might be visible).

Depending on the current view some filters may not have an effect, i.e. the view only contains symbol names but no labels or the model does not have certain special values.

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


