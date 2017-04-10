## Setup Your Ubuntu Test Server

#### 1. install open-ssh server

```bash
sudo apt-get install openssh-server
```
#### 2. install and configure Java 7

```bash
sudo add-apt-repository ppa:webupd8team/java
sudo apt-get update
sudo apt-get install oracle-java7-installer
...
export JAVA_HOME=/usr/lib/jvm/java-7-oracle
```
Reference: 
http://blog.csdn.net/longshengguoji/article/details/38466915
http://www.linuxidc.com/Linux/2014-05/101038.htm

#### 3. install ia32 libs
```bash
sudo apt-get install -y libc6-i386 lib32stdc++6 lib32gcc1 lib32ncurses5 lib32z1
```
Reference: http://www.cnblogs.com/sink_cup/archive/2011/10/31/ubuntu_x64_android_sdk_java.html

#### 4. install Android SDK
```bash
cd ~/Downloads/
wget http://dl.google.com/android/android-sdk_r22.6.2-linux.tgz
tar -zxvf android-sdk_r22.6.2-linux.tgz
echo 'export ANDROID_HOME="'$HOME'/Downloads/android-sdk-linux"' >> ~/.bashrc
echo 'export PATH="$PATH:$ANDROID_HOME/tools:$ANDROID_HOME/platform-tools"' >> ~/.bashrc
```

### Setup AndJoin
Unzip the package you downloaded to a directory, e.g. /home/your_username/workspace/AndJoin

Start an Android emulator (avd or Genymotion emulator), or connect a Android device to the host machine via USB cable.
#### test your environment
```bash
$cd /home/your_username/workspace/AndJoin
your_username@your_hostname:~/workspace/AndJoin$ ./AppTester.py example
```
make sure you get something like below from the output.
```bash
---------------------------------------------------------------------------------------------------------------
[Main] Log verbosity set to INFO
[Main] Test suite specified: example
[Main] Build number not specified, use latest build.
---------------------------------------------------------------------------------------------------------------
output:List of devices attached 
014697590A01F00F

INFO     Found 1 device(s).
```
(If you encounter other error, check your server setup first and contact me whenever necessary. Make sure you send me the full log output so I can help.)
