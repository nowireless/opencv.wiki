Welcome to the opencv wiki!

## Building
```bash
mkdir /content
cd /content
git clone git@github.com:nowireless/opencv.git
git clone git@github.com:opencv/opencv_contrib.git

export PATH=/home/parallels/Android/Sdk/tools:$PATH
export ANDROID_NDK=/home/parallels/Android/Sdk/ndk/21.3.6528147
export ANDROID_SDK=/home/parallels/Android/Sdk

cd /content/opencv/platforms/android
time ./build_sdk.py /content/build /content/opencv
```