This page will teach you how to build sm64ios.  **Please note that a Mac or MacOS virtual machine is required for this process.**

## Prerequisites
1. Install Xcode through the App Store or [manually](https://developer.apple.com/download/all/?q=xcode).
2. Open Terminal and install brew: `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`
3. Install GNU make: `brew install make`
4. Install gcc@10: `brew install gcc@10`
5. Install mingw-w64: `brew install mingw-w64`

### Building SDL2 for iOS
1. Download SDL2's source code (SDL2-2.x.x.zip under "Source Code"): https://www.libsdl.org/download-2.0.php
2. Once downloaded and extracted, open `SDL2-2.x.x/Xcode/SDL/SDL.xcodeproj`.  An Xcode window should pop up with the SDL project loaded
3. Switch your current target to `SDLmain-iOS > Any iOS Device (arm64, armv7)` \
4. Build by pressing Command + B or by going to "Product > Build"
5. Switch your current target to `Static Library-iOS > Any iOS Device (arm64, armv7)`
6. Build by pressing Command + B or by going to "Product > Build"
7. Under the Project Navigator, expand "SDL > Products", right click the white-colored `libSDL2.a` and hit "Show in Finder"
8. Copy both `libSDL2.a` and `libSDL2main.a` and keep them in your clipboard for the next step

### Copying SDL2 Libraries
1. Create a working directory, you can call it whatever you want
2. Inside that directory, create a folder called `ioslibs`.  Inside ioslibs, create a folder called `include` and another called `lib`
3. Paste `libSDL2.a` and `libSDL2main.a` into `lib`
4. Navigate back to your `SDL2-2.x.x` folder you downloaded earlier and copy the `include` folder and paste it _inside_ `ioslibs/include`.  Rename it to `SDL2`.
5. Your folder structure should look like this:
```
ioslibs/
├── include/
│   ├── SDL2/
│      └── <All of SDL2's include files>
└── lib/
    ├── libSDL2.a
    └── libSDL2main.a
```

## Building sm64ios
1. Open Terminal and enter your working directory: `cd <Working directory path>`
2. Clone sm64ex-ios: `git clone https://github.com/ckosmic/sm64ex-ios.git`
3. Place your copy of SM64 (baserom.\<version>.z64) inside `sm64ex-ios`
4.