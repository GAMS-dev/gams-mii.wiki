# GAMS Model Instance Inspector (MII)

![image](https://github.com/user-attachments/assets/977f7e45-0bd6-480e-b373-3ca9391eed01)



All the `Predefined Views` are sticky and can be saved (cloned). These saved views can also be modified without affecting the view the are cloned from. This way you can get multiple `postopt` views, showing you different sets of information. Also `postopt` is not a report... it is a view you can configure. Any view shows a specific type of information.

-----------
> * [ ] Rows and Columns in `postopt` by default are all deselected. I would suggest that they all be selected so that if the user is still exploring the tool they can get some output. However, when they are all deselected there is no output.

This is by design and there is a text that informs the user to configure the view.

The reason for this approach is that the view generation will take some time for large models and the amount of information is too much for the user. The user should select specific symbols and attributes he is interested in.

