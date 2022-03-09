## How to use the extension?

First of all download the extension from the Visual Studio Marketplace. 

Some things to take in mind using the extension:

### 1. `This file is not displayed in the editor because it is either binary or uses an unsupported text encoding. Do you want to open it anyway?`
![afbeelding](https://user-images.githubusercontent.com/79206232/157445381-07c9adb7-0abe-4a5b-b848-4b95010288c2.png)

You tried to open a compiled file, this extension cannot translate this type of text to `TI-BASIC` code, you can open the file in with the TI Connect app and copy the code into your editor.

### 2. Sorry. It appears that the program `file.8xp` was created for a calculator type that is not supported in this version.

![afbeelding](https://user-images.githubusercontent.com/79206232/157446646-003cc5cf-3d27-4ae1-91cb-9eb7ada9d82d.png)

The Ti Connect app can only open compiled versions of the program, when trying to open the file it does not find the proper format needed for a compiled `TI-BASIC` script. Open your file in Visual Studio Code and copy the text into the TI Connect app. Do not use the same file as where the text is located, the app will overwrite it.

## Which calculators are supported?

Mainly the TI-89 plus CE-T. You can most likely use this extension for other calculators, but syntax may vary, thus some things might not work as intended.