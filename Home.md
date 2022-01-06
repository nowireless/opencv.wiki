Welcome to the opencv wiki!

## Building
Install Android Studio
* In the SDK manager
  - Select the required Android SDK platforms
    - 11
    - 10
    - 7.1
    - 7.0
  - Select NDK side by side under SDK Tools
* Build this project: https://github.com/KennedyRoboEagles/FTC2021-FreightFrenzy
  - This will prompt to install the required NDK project, and allow the project to cleaning build. 
    > There is probably a better way todo this via just Android Studio.

> The following has been tested on Ubuntu 20.04
Install build dependencies:
```bash
sudo apt install \
  ccache \
  build-essential \
  git \
  cmake \
  ninja-build
```

Build OpenCV:
```bash
mkdir /content
cd /content
git clone git@github.com:nowireless/opencv.git
git clone git@github.com:opencv/opencv_contrib.git

export PATH=/home/$USER/Android/Sdk/tools:$PATH
export ANDROID_NDK=/home/$USER/Android/Sdk/ndk/21.3.6528147
export ANDROID_SDK=/home/$USER/Android/Sdk

cd /content/opencv/platforms/android
time ./build_sdk.py /content/build /content/opencv
```