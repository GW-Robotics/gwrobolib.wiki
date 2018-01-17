Depending on what you need this library for, there are a few different steps to take during installation.

# For Library Usage
These instructions are for the average user who is using this library to write code for a robotics project. It is assumed that you are using the [Arduino IDE](https://www.arduino.cc/en/Main/OldSoftwareReleases).

1. Navigate to your Arduino libraries directory (commonly "C://USERNAME/Documents/Arduino/libraries")
2. Run the following command in Git Bash or other terminal: `git clone https://github.com/GW-Robotics/gwrobolib.git`

# For Library Development
These instructions are for users developing new functionality for this library.

1. Follow the above instructions
2. Run the following command to initialise all submodules: `git submodule update --init --recursive`