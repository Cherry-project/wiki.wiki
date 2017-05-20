# Application
Mobile app written in JavaScript (NodeJS, Cordova, Angular2 & Ionic2)

## Installation 

### Node.js (NPM : Node Package Manager)
1. Visit https://nodejs.org/en/download/
2. Select the right version for your OS
3. Download and install

### Ionic
1. Open your terminal
2. `npm install -g cordova ionic` or `sudo npm install -g cordova ionic`

## Usage

### App container
1. cd app/ + ( FIRST time : npm install )
2. ionic serve
Done !
3. Ctrl+C to stop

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
