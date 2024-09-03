# GAMS Model Instance Inspector (MII)

![image](https://github.com/user-attachments/assets/770992a1-bc74-4495-94f7-eb45d3dd25dd)

## Load a model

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


