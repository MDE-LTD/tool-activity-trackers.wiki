Visual Basic for Applications is a useful language to learn when using Microsoft applications, mainly Office based
1. Excel
2. Word
3. Visio
4. PowerPoint

Excel prototyping is a quick approach to lashing up a demo application before it is used to derive requirements for a specific application which is typically standalone or web-based with a database backend.

# Visual Basic Editor
Typically the Visual Basic Editor does not come with colour scheme options, although for some programmers this is desirable, especially if a dark theme is required.  There is an application developed on GitHub called [VBE Theme Editor](https://github.com/gallaux/VBEThemeColorEditor) which automates most of the process for updating VBE to use a dark theme.  To achieve this follow these steps after downloading the application:
1. Close any Office Applications
2. Run VBE Theme Editor
3. Select the theme you'd like (VS2012 Dark Theme comes with the application)
4. Press the button "Apply theme to VBE.DLL"
5. Locate the VBE.DLL file

A backup of the original DLL file is made by default in case anything goes wrong.  Sometimes it is best to run a search for the VBE7.DLL file in the _C:\Program Files (x86)_ folder as it can be hard to find.  An example location for Office365 is:

> C:\Program Files (x86)\Microsoft Office\root\vfs\ProgramFilesCommonX86\Microsoft Shared\VBA\VBA7.1
