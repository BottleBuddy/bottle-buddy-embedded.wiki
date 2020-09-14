# Setting up Bottle Buddy Embedded

**This guide is for Windows only. Linux and MacOS guides are currently in development**

As of 9/14/20, we have decided to use [PlatformIO](https://platformio.org/) as our IDE of choice to flash the Arduino esp32dev board. One of our goals is to make it as easy as possible to get started developing with as little prereqs as possible. With that said, there are a few software packages you need to have installed before you are ready to start contributing:
1. Ensure you have `Python` (version >= 3.4) installed on your machine.
2. Install [Microsoft Visual Studio Code](https://code.visualstudio.com/). This should be easily completed with VS Code's install wizard (default settings should all be fine).

For this tutorial, we have compiled some pictures of VS Code's UI with red boxes to guide you. `PlatformIO` is not its own IDE; it is an extension for Microsoft VS Code. Thus, the first step is to install the extension within VS Code. First click on the `Extensions` tab on the left:

![extensions](https://github.com/BottleBuddy/bottle-buddy-embedded/blob/develop/assets/img/extensions.png)

This should bring up a search bar. Search for `PlatformIO` and click install:

![install-platformio](https://github.com/BottleBuddy/bottle-buddy-embedded/blob/develop/assets/img/install-platformio.png)

The installation will most likely take a few minutes and you will have to restart VS Code. Once this is done, you should see a new tab called `PlatformIO` on the left underneath `Extensions`. From here, we need to clone the Bottle Buddy Embedded repository. To do this, first navigate to wherever you would like the project directory to live on your filesystem, then run the following commands:
- `git clone https://github.com/BottleBuddy/bottle-buddy-embedded.git`
- `cd bottle-buddy-embedded && git checkout develop`

The last step is to create a new `PlatformIO` project from the repo you just cloned. First, click the `PlatformIO` tab on the left. Then, on the menu that opens up, click `Quick Access > PIO Home > Open`:

![open-platformio-home](https://github.com/BottleBuddy/bottle-buddy-embedded/blob/develop/assets/img/open-platformio-home.png)

Next, open the project using the repo you cloned by clicking `Open Project`:

![open-project](https://github.com/BottleBuddy/bottle-buddy-embedded/blob/develop/assets/img/open-project.png)

Once you click Open Project, navigate to the root directory of the repository (so you _should_ enter the `bottle-buddy-embedded` folder) to create the project. You should see a big blue button that says 'Open "bottle-buddy-embedded"'. **It is very important that you choose the root directory of the repository to create the project and the blue button says 'Open "bottle-buddy-embedded"'.**:

![choose-dir](https://github.com/BottleBuddy/bottle-buddy-embedded/blob/develop/assets/img/choose-dir.png)

From here, you are (hopefully) ready to flash the board!! There should be a blue footer at the bottom of your screen that allows you to compile and flash to the board:

![flash](https://github.com/BottleBuddy/bottle-buddy-embedded/blob/develop/assets/img/flash.png)

The check mark compiles the code only, while the arrow compiles and flashes the board. At this point, you should be able to compile the code with no problems, however you might run into some problems when trying to flash the board. If you get an error pertaining to what port you are using to flash, then verify that the `upload_port` key underneath `[env:esp32dev]` within the `platformio.ini` file (which is located at the root of the repository) is set to the correct port you are using on your computer to flash the board (you can find the port you are using in Device Manager on Windows). If you are using the right port and still unable to flash the board, then it may be a problem with your computer's hardware (for example, when I tried to flash my board the first time, it only worked from certain USB ports on my machine).

# Branching Strategy
We will be using [GitFlow](https://datasift.github.io/gitflow/IntroducingGitFlow.html) for our git workflow.

All PR's will be created off of the `develop` branch of the form `{type}`/`{short_description}`.
* `{type}` = type label
* `{short_description}` = short description of the PR

Type labels are used to label the category of a contribution. The options are as follows:
* `feature` - The contribution adds a new feature to the project
* `enhancement` - The contribution improves the user's experience (in our case the user is the Bottle Buddy team)
* `component` - The contribution implements a major piece of architecture
* `bug` - The contribution fixes a bug in the Bottle Buddy Embedded code base
* `setup` - The contribution installs a new tool or something similar

# Arduino IDE setup
In order to flash the Arduino board using the Arduino IDE, follow these setup steps:
* Copy the json file located at the root of the repository on the `develop` branch into `File > Preferences > "Additional Boards Manager URLs"`
* Navigate to `Tools > Boards > Boards Manager`, then search for esp32 and install the latest version
* Navigate to `Tools > Boards > ESP32 Arduino` and select `ESP32 Dev Module`
* Plug in the device to your computer. Now go to `Device Manager > Ports(COM & LPT)` and identify which `COM` port is in use e.g. `COM3`
* Navigate to `Tools > Port` and select the correct port
* Now, when uploading code, hold down the `IO0` button next to the USB port on the device to allow connection

