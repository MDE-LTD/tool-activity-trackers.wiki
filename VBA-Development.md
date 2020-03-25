Visual Basic for Applications is a useful language to learn when using Microsoft applications, mainly Office based
1. Excel
2. Word
3. Visio
4. PowerPoint

Excel prototyping is a quick approach to lashing up a demo application before it is used to derive requirements for a specific application which is typically standalone or web-based with a database backend.

# Visual Basic Editor
Typically the Visual Basic Editor does not come with colour scheme options, although for some programmers this is desirable, especially if a dark theme is required.  To achieve this the DLL file needs editing (HexEdit) and the registry strings updating for background and foreground colours.

## DLL Hex Edit
There is an application developed on GitHub called [VBE Theme Editor](https://github.com/gallaux/VBEThemeColorEditor) which automates some of the process related to DLL Hex editing for updating VBE to use a dark theme.  To achieve this follow these steps after downloading the application:
1. Close any Office Applications
2. Run VBE Theme Editor
3. Select the theme you'd like (VS2012 Dark Theme comes with the application)
4. Press the button "Apply theme to VBE.DLL"
5. Locate the VBE.DLL file

A backup of the original DLL file is made by default in case anything goes wrong.  Sometimes it is best to run a search for the VBE7.DLL file in the _C:\Program Files (x86)_ folder as it can be hard to find.  An example location for Office365 is:

> C:\Program Files (x86)\Microsoft Office\root\vfs\ProgramFilesCommonX86\Microsoft Shared\VBA\VBA7.1


## Editor Colours and Fonts
Rather than editing in the VBE settings it is quicker to edit certain strings in the registry key "Common":
> HKEY_CURRENT_USER\Software\Microsoft\VBA\6.0\Common\

If VBE settings have never been edited before the required strings won't be in the Registry (defaults if blank), so it is best to edit one setting in the VBE so the registry strings are created under the Key "Common".  To do this navigate to this area in the VBE:
> VBE Editor - Tools -> Options -> _Editor Format_ Tab

Now in Registry Editor you should see the following strings under the key "Common" and can change their values
* CodeBackColors = 2 7 1 13 15 2 2 2 11 9 0 0 0 0 0 0
* CodeForeColors = 13 5 12 1 6 15 8 5 1 1 0 0 0 0 0 0
* FontFace = Consolas

The settings above work well for the theme "VS2012 Dark"