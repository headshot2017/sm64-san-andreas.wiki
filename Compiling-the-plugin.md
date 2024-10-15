NOTE: If you have the Steam version of GTA SA, use the [San Andreas Downgrader](https://gtaforums.com/topic/927016-san-andreas-downgrader/) tool to bring it to v1.0

**NOTE 2: You can download an already-compiled build of the plugin and save yourself the hassle of compiling it!<br/>
This requires you to be logged in to a GitHub account.**

# Downloading a pre-compiled build

* Go to the [Actions](https://github.com/headshot2017/sm64-san-andreas/actions) page
* Click the first item that appears in the "workflow runs" list
* Scroll down to "Artifacts" and click "sm64-san-andreas-release"
* Extract the zip's contents to your GTA SA "scripts" folder.
* Place the ROM on the GTA SA folder where gta_sa.exe is, and make sure the file name of the ROM is `sm64.us` (OR `sm64.us.z64` if you have file extensions enabled)

If you can't click the release artifact, make sure you're logged in.

If you still wish to compile the plugin yourself, read on.

# Setting up Code::Blocks and mingw-w64
* First, go to the [Code::Blocks download page on FossHUB](https://www.fosshub.com/Code-Blocks.html) and select the 32-bit version:<br/>
![image](https://user-images.githubusercontent.com/36455681/229340635-36ee74b5-2d06-45b3-8d30-ff94a4032815.png)

* Leave the component selection as is, and install<br/>
![image](https://user-images.githubusercontent.com/36455681/229340853-fd4bfb3f-08f6-4996-b5a9-ee58cfff1f25.png)

* Click "Yes" when it asks you if you want to run Code::Blocks now<br/>

* Ignore the compiler auto-detection and click OK<br/>
![image](https://user-images.githubusercontent.com/36455681/229340960-aa33dbfd-3773-488d-8148-8fffd9d18c8e.png)

* Minimize Code::Blocks for now.

* Download the latest version of the [mingw-w64 compiler on GitHub](https://github.com/niXman/mingw-builds-binaries/releases). **SELECT THE FILE THAT SAYS "i686-(version)-release-posix-dwarf-msvcrt"**

* Open the downloaded 7z file with 7-Zip or WinRAR (I will be using the former), and extract or copy the **mingw32** folder directly to the **C:\ drive**<br/>
![image](https://user-images.githubusercontent.com/36455681/229382687-fc0c9701-8867-456e-9f65-f4e9c1cedfe1.png)

* Go back to Code::Blocks and open the compiler settings window (**Settings** > **Compiler settings**)<br/>
![image](https://user-images.githubusercontent.com/36455681/229341381-c1104cf2-a864-4c0c-9e58-0378072f3dac.png)

* Make sure "Selected compiler" is **GNU GCC Compiler**.
* Go to the "Toolchain executables" tab and make sure it looks exactly like this. Change the **Compiler's installation directory**, **C compiler**, **C++ compiler** and **Linker for dynamic libs**:<br/>
![image](https://user-images.githubusercontent.com/36455681/229341578-cf7f8a44-1673-44ec-af85-9a280b33beb0.png)

* Click OK. Code::Blocks and the mingw-w64 compiler are now set up. Close Code::Blocks for now

# Downloading plugin-sdk

* Go to this GitHub fork of [plugin-sdk](http://github.com/headshot2017/plugin-sdk)
* Click the green "Code" button and Download ZIP<br/>
![image](https://user-images.githubusercontent.com/36455681/229341830-9e8a9499-ad20-49ff-9956-aaaf0a434b33.png)
* Open the zip, and extract or copy **plugin-sdk-master** to the **C:\ drive** as well, just like with mingw-w64
* Go inside the newly extracted **C:\plugin-sdk-master**
* Open the "installer-launcher" program

![image](https://user-images.githubusercontent.com/36455681/229342047-98588c91-9472-403a-a9e0-6826169bc42c.png)
* On "Setup Plugin-SDK environment variables", change the first two: **Plugin-SDK folder**, and **GTA San Andreas** folder. Use the "..." button to navigate to their locations
  * **Plugin-SDK folder**: The folder where you extracted plugin-sdk. C:\plugin-sdk-master
  * **GTA San Andreas folder**: The folder where you installed GTA San Andreas. In case of Steam version it should be inside here: `C:\Program Files (x86)\Steam\steamapps\common`
  * Make sure to click the "Set" buttons afterwards

* On "Create Plugin-SDK solution/workspace", select Code::Blocks from the dropdown list, and click Generate
* You should now see this file in the plugin-sdk folder: `plugin.workspace`<br/>
![image](https://user-images.githubusercontent.com/36455681/229342441-5ca50720-479e-472f-b8d8-9d1be3317991.png)

* Re-open Code::Blocks, click "Open an existing project", then navigate to **C:\plugin-sdk-master**, and open the `plugin.workspace` file.
  * If Code::Blocks asked you if you want to associate file types and selected yes, you can open the plugin workspace file by double-clicking it

* On the "Projects" pane in the left, right click **plugin_sa** and select **Build options...**<br/>
![image](https://github.com/user-attachments/assets/8e961b6e-2435-492a-aec8-378dfcc0fd24)
* For "Release" and "Debug", disable all the "Have g++ follow the C++ language standard" checkboxes if any are checked:<br/>
![image](https://github.com/user-attachments/assets/f88cf6b2-517e-4324-9213-6f211bd9c7f2)
* Next, while still on the Project build options window, click "plugin_sa" on the top left.
  * If you get a message asking if you want to apply changes, click Yes
* Go to "Other compiler options" and write `-std=gnu++23`<br/>
![image](https://github.com/user-attachments/assets/61b2e61b-e866-4d3d-8acc-cdfd92e814ef)
* Now click OK at the bottom of the Project build options window to save all these changes

* Returning to the "Projects" pane in the left, make sure **plugin_sa** is selected by double-clicking it:<br/>
![image](https://user-images.githubusercontent.com/36455681/229342833-708ca8b6-fba5-46fe-ae23-b8368a0f4ea0.png)
* Click the "+" icon on plugin_sa, "Resources", "shared", right-click "plugin.rc" and remove it from project. This file will not compile under mingw-w64 so we don't need it<br/>
![image](https://user-images.githubusercontent.com/36455681/229370395-ca229969-311e-4022-9070-84ab91643dae.png)
* For the build target. make sure "Release" is selected instead of "zDebug":<br/>
![image](https://user-images.githubusercontent.com/36455681/229342880-baf6cd6c-ab49-494d-b04e-1e3183070624.png)
* Click the gear icon on the left, or press CTRL+F9 to start building plugin_sa<br/>
![image](https://user-images.githubusercontent.com/36455681/229342930-30f764fe-5790-45d0-b1c4-3ee4f23a0ff7.png)
  * In case of errors, click "Build log" on the bottom (NOT "Build messages"), copy everything and report this to [Issues](http://github.com/headshot2017/sm64-san-andreas/issues), or contact me on the [PC Port Central](https://discord.gg/7k9AzWjhzw) Discord at #mario-in-gta-sa

* Assuming there are zero errors (warnings do not matter), close the plugin workspace<br/>
![image](https://user-images.githubusercontent.com/36455681/229343099-1619ad3c-9622-4fc9-b254-ce9b6155f9f5.png)

* plugin-sdk for GTA SA is now compiled! For the final phase we move on to sm64-san-andreas.

# Downloading sm64-san-andreas
* Go to [this mod's GitHub page](http://github.com/headshot2017/sm64-san-andreas)
* Click the green "Code" button and Download ZIP
* Open the ZIP and extract the sm64-san-andreas-master folder anywhere. Does not need to be directly in the C:\ drive
* Go inside the extracted folder and open `sm64-san-andreas.workspace` with Code::Blocks
* The Projects tab on the left should now look like this:<br/>
![image](https://user-images.githubusercontent.com/36455681/229343490-da953a80-efe9-4162-aaad-d4870c863317.png)
* Double-click **libsm64** to select it for compiling
* For the build target. make sure "Release" is selected instead of "Debug":<br/>
![image](https://user-images.githubusercontent.com/36455681/229342880-baf6cd6c-ab49-494d-b04e-1e3183070624.png)
* Click the gear icon on the left, or press CTRL+F9<br/>
![image](https://user-images.githubusercontent.com/36455681/229342930-30f764fe-5790-45d0-b1c4-3ee4f23a0ff7.png)
* Assuming there are zero errors (warnings do not matter), double-click the **sm64-san-andreas** project, right below libsm64, to select it.
* Repeat the build target steps but this time it should say "GTASA Release"
* Click the gear icon or CTRL+F9 again to compile the actual plugin itself
  * If you see this, just click OK ignore it<br/>
  ![image](https://user-images.githubusercontent.com/36455681/229343645-537daadc-71c5-487e-ba20-0d879709c198.png)
    * However just to make sure, head on over to your GTA SA install folder and create a folder named "scripts", if it doesn't exist, to avoid further trouble
* Wait for compilation to finish
* If your GTA SA "scripts" folder looks like this, you're good to go!<br/>
![image](https://user-images.githubusercontent.com/36455681/229343827-16d9d24f-b813-426b-9ce9-fa5105806b75.png)
