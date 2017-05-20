# How to run on a device your app on windows

## [Tutorial](https://www.linkedin.com/pulse/ionic-installation-windows-vijay-balkrishna-konduskar)
- Follow this tutorial
- And for JAVA_HOME be Carefull on windows you have to put this type of path for your jdk:
`JAVA_HOME=C:\PROGRA~1\Java\jdk\`

## Build
- ionic build android

## Run 
- Plug your device
- Enable developper mode and in this mode enable remote debogging USB or Débogage [Tuto](https://developer.android.com/studio/run/device.html)
- ionic run android --devices
- go to chrome://inspect [Tuto](https://docs.ionic.io/tools/developer/#chrome-inspector)
- inspect the view of your device
