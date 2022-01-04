This document provides answers to frequently asked questions regarding the Magic Lantern Java2D Studio.

## Table of Contents
* [How do I add a user to the wizzerworks group?](#how-do-i-add-a-user-to-the-wizzerworks-group)
* [Is there a console for output from the mastering tools?](#is-there-a-console-for-output-from-the-mastering-tools)
* [How do you change the mastering tools' input parameters?](#how-do-you-change-the-mastering-tools-input-parameters)
* [How do you bring up the table editor for a Digital Workpint?](#how-do-you-bring-up-the-table-editor-for-a-digital-workpint)

# How do I add a user to the wizzerworks group?

On Linux, use

````
sudo usermod -a -G wizzerworks <user>
````

# Is there a console for output from the mastering tools?

Yes, a console for tracking the output from the mastering tools is available. Use the _**"Window->Show View->Other..."**_ menu to bring up a list of views. Then select the _**"Magic Lantern Studio->DPP Mastering Console"**_ in the dialog panel.

# How do you change the mastering tools' input parameters?

To modify the argument values for the Digital Playprint mastering tools, right-click the Digital Workprint, _.dwp_, file in the **Project Explorer**. Select the **Properties** menu item to bring up the properties dialog panel. On the left-hand side of the panel, choose the **"Magic Lantern Mastering"** category. Six tabs will be displayed showing the parameters that may be modified to gauge the behavior of the mastering tools.

For example, you should see the following for the _Simple_ project (_Simple.dwp_):

![Mastering Properties Dialog Example](https://github.com/magic-lantern-studio/mle-documentation/blob/master/images/MagicLanternStudioMasteringProperties.png)

# How do you bring up the table editor for a Digital Workpint?

To open the table editor for a Digital Workprint, simply right-click on a _.dwp_ file in the **Project Explorer**. Then select the **DWP Table Editor** menu entry from the pop-up menu.

In addition to the **Table Editor** view, you should also see a **Properties** view and an **Outline** view. You can use the _Outline_ view to navigate the Digital Workprint entries.

Click on the value in the **Attribute Value** column to modify a DWP item value.