If you're a complete beginner, then this is the guide for you!

# I'm on Windows
1. Download the _Visual Studio Community Edition_ installer from [visualstudio.microsoft.com/vs/](https://visualstudio.microsoft.com/vs/) and run it.
   - What about Visual Studio Code? Visual Studio is not the same as Visual Studio Code. Don't use Visual Studio Code for C/C++ development unless you're an expert. If you're reading this page, that's not you. 
2. Choose the latest Visual Studio version. When you are prompted to install additional modules, select the _Desktop Development in C++_ module. 
3. Hit install and wait for it to finish.
4. Open Visual Studio. After completing the first-launch setup, you'll see a window that looks like this:
  - <img width=540 src="https://github.com/Ravbug/sdl3-sample/assets/22283943/ecce5e87-b04b-42b9-a531-c3a80b6de554">
5. Press _Clone a Repository_. Paste `https://github.com/Ravbug/sdl3-sample` into the _Repository Location_ field. Then press Open
6. Select _Folder View_ in the Solution Explorer - Views panel
  - ![image](https://github.com/Ravbug/sdl3-sample/assets/22283943/bf589a63-5751-4511-9228-a9a291567792)
7. Select _sdl-min.exe (Debug\sdl-min.exe)_ in the dropdown under the green run button. 
![image](https://github.com/Ravbug/sdl3-sample/assets/22283943/c03e5d91-c4a6-4c3d-a114-d3a3dcfb88a1)
8. Press the green triangle button to build and run. If all goes well, you'll see this! 
  - ![image](https://github.com/user-attachments/assets/30e27eb0-85d6-4dad-9c78-4efb1f41c245)
9. To modify the sample, find the `main.cpp` file in the Solution explorer. 
  - ![image](https://github.com/Ravbug/sdl3-sample/assets/22283943/bb095448-eb67-42a5-b665-04f9124e133c)



# I'm on Mac
1. Install [Xcode](https://apps.apple.com/us/app/xcode/id497799835?mt=12) via the App Store. 
2. Wait for Xcode to finish installing.
3. Download CMake from [cmake.org/download](https://cmake.org/download/). Find "Latest Release", then find "Binary Distributions" and find the link labeled "macOS 10.13 or later."
4. Open the downloaded `.dmg` file, and drag CMake to the Applications folder.  
5. Use Spotlight (cmd+Space) to open Terminal. You'll see a window that looks like this: <img width="682" alt="terminal" src="https://github.com/Ravbug/sdl3-sample/assets/22283943/1321d401-e5eb-495a-a5b6-e77a4fb09f6c">
6. The terminal window is currently at your Home folder. If you type `ls` and hit enter, you'll see your Documents, Desktop, Downloads, and other folders listed there. Type `cd ~/Downloads` and hit enter. The terminal is now in your Downloads folder. 
7. We're now going to download the code for this repository. In the terminal window, run `git clone https://github.com/Ravbug/sdl3-sample --recurse-submodules --depth=1`
   - What did this do? It told `git` to download the code for the sample, as well as the code for SDL (`--recurse-submodules`) and to not download the entire change history (`--depth=1`). 
8. We're done with the terminal now, so you can close it. 
9. Open CMake. You'll see a window that looks like this: 
   - <img width="787" alt="image" src="https://github.com/Ravbug/sdl3-sample/assets/22283943/9e90ead1-ac33-4068-9e6f-43755aa8f18a">
10. Click the `Browse Source` button and select the `sdl3-sample` folder. It'll be in your Downloads folder if you followed along with the earlier steps. 
11. Click the `Browse Build` folder. Make a new empty folder somewhere using the `New Folder` button in the Open dialog, then press `Open`.
12. Press the `Generate` button at the bottom of the CMake window. Choose the Xcode generator. Leave the other settings to their defaults. 
   - <img width="347" alt="image" src="https://github.com/Ravbug/sdl3-sample/assets/22283943/10747f40-bcb1-4c58-a074-1e790f1d710e">
13. Wait for this to complete. It can take around 5-10 minutes. You'll see some logging appear in the blank area at the bottom of the CMake window. When it completes, you'll see some red text appear in the CMake window. This is OK. 
   - What is this doing? CMake is creating an Xcode project file for you. 
14. Press the `Open Project` button at the bottom of the CMake window. This will launch Xcode on the generated project file. 
15. Press the Run button. Xcode will build SDL and the example code, then launch it. If all goes well, you should see this! 
   <img width="512" alt="image" src="https://github.com/user-attachments/assets/a2740ed8-ffaf-4239-8cc6-1e71e30847fc" />

16. Start modifying this sample (`main.cpp`) to add your own things to it. If you add additional `.cpp` or `.h` files, You'll need to press `Generate` in the CMake window again so that CMake adds them to the Xcode project. 


# I'm on Linux
Because you're on Linux, this section will be shorter than the others as familiarity with a terminal, git, and package managers is expected. If you don't know any of the terms I just mentioned, then please learn about those first. 
1. Open your favorite terminal and use your package manager to install:
    - clang or gcc
    - cmake
    - git
    - X11 development libraries (if you use X11)
    - Wayland development libraries (if you use Wayland)
    - ALSA, Pulse, or JACK development libraries (for sound output)
    - OpenGL development libraries (for hardware accelerated rendering)
2. `cd` to where you want the sample to download
3. `git clone https://github.com/Ravbug/sdl3-sample --recurse-submodules --depth=1`
4. `cd sdl3-sample`
5. `cmake -S . -B build`
   - CMake will generate a Makefile by default. If you want to generate a Ninja file instead, add `-G Ninja` to the command. You will also need to install Ninja via your package manager. 
6. Wait for CMake to finish generating a Makefile inside the `build` subfolder
7. `cmake --build build --parallel --target sdl-min`
8. If all goes well, you'll have a runnable executable inside `build`. If you run it, you should see a rainbow window appear. 
9. Start modifying this sample (edit `main.cpp` in the `sdl3-sample` folder) to add your own things to it.

# I'm on Windows and I want to use MinGW
Unless you have a specific need, we highly recommend not using MinGW. Windows users should instead follow the Windows guide at the top of this page. However, if you *must* use MinGW, follow the steps below:

1. Install MSYS2 from https://www.msys2.org/. This is the most pain-free distribution of MinGW and the easiest to get working. 
2. Open the MSYS2 UCRT64 terminal. You can find this by searching for "MSYS2 UCRT64" in your Windows start menu. <img width="552" height="452" alt="image" src="https://github.com/user-attachments/assets/e61dabd4-b3a0-4b28-80ef-f2ba26658567"/>
3. Execute the following command in your MSYS2 UCRT64 terminal to install the compiler, CMake, Ninja, and git. `pacman -S mingw-win64-ucrt-x86_64-gcc mingw-w64-ucrt-x66_64-ninja mingw-w64-ucrt-x86_64-cmake git`
4. Clone the repository with this command: `git clone https://github.com/Ravbug/sdl3-sample --depth=1 --recurse-submodules`
5. Move your terminal into the root folder of the repository: `cd sdl3-sample`
6. Configure the CMake build system into a folder named "build": `cmake -S . -B build`
7. Compile the project: `cmake --build build`
8. Move your terminal into the folder containing the exe: `cd build`
9. Run the program! `./sdl-min.exe`
10. Start modifying this sample (edit `main.cpp` in the `sdl3-sample` folder) to add your own things to it. Then re-run steps 7-9 to re-run and see the results of your changes. 
