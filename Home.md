Welcome to the Mac-Environment-Setup wiki!

**Set write permissions on imp directories once for all**:

` sudo chown -R $(whoami) /usr/local/lib/node_modules`

 `sudo chown -R $(whoami) /usr/local/bin`


**Set environment variables for Mac**: 

1. export ANDROID_HOME=/Users/username123/Library/Android/sdk
2. export PATH=${PATH}:$ANDROID_HOME/tools:$ANDROID_HOME/platform-tools
3. export JAVA_HOME=/Library/Java/JavaVirtualMachines/jdk-9.0.1.jdk/Contents/Home
4. export PATH=$JAVA_HOME/bin:$PATH


**Read or list all env variables**:

`printenv`

**Creating bash profile for first time use to store env vars**:

First create a ~/.bash_profile from terminal:

`touch ~/.bash_profile`

then type the following:

`open -a TextEdit.app ~/.bash_profile`

add below to the textedit which is open:

`export TOMCAT_HOME=/Library/Tomcat/Home`

Save document in TextEdit and everything is saved globally.

**Find History of commands in Mac Terminal window**:

Enter search text and press Ctrl + R and then i search review appears press arrow to select the one you are looking for