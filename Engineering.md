# Setting up Bottle Buddy Embedded
* Prerequisites: Please complete the following steps first:
    * Ensure you have `Python` (version >= 3.4) installed on your machine
* Clone the repository
* Execute the `Python` script located at `scripts/install_bbe.py`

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
* Copy this link into `File > Preferences > "Additional Boards Manager URLs"`: https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json
* Navigate to `Tools > Boards > Boards Manager`, then search for esp32 and install the latest version
* Navigate to `Tools > Boards > ESP32 Arduino` and select `ESP32 Dev Module`
* Plug in the device to your computer. Now go to `Device Manager > Ports(COM & LPT)` and identify which `COM` port is in use e.g. `COM3`
* Navigate to `Tools > Port` and select the correct port
* Now, when uploading code, hold down the `IO0` button next to the USB port on the device to allow connection

