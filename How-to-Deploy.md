### Requirements for the operating system Windows

* [Git](http://gitforwindows.org)
* [Node JS](https://www.npmjs.com/get-npm)
* [Python](https://www.python.org/downloads)

### Get the Repository

#### By Cloning the Github Repository

In the computer's terminal:

```terminal
$ git clone https://github.com/levindoneto/IoT-Modelling-Tool.git
```

#### By downloading the ZIP file

In this [page](https://github.com/levindoneto/IoT-Modelling-Tool):

1. Click _Clone or download_
2. Click _Download ZIP_

### Run the platform
#### Create the Local Server
1. Go to the repository's folder on your machine.
2. Go to _scripts/_.
3. In the computer's terminal.
4. Run the right script which matches with your configurations (init_Py<2||3>.sh).

#### Windows
##### Requirement
*  [CygWin](https://cygwin.com/install.html) or [GitHub for Windows](https://desktop.github.com) (Double-click on the scripts for running them).

##### Python 2.x
```terminal
$ sh init_Py2.sh
```
##### Python 3.x
```terminal
$ sh init_Py3.sh
```
#### Linux

*  **Python** is by default already installed on the operating system Linux.

##### Python 2.x
```terminal
$ bash init_Py2.sh
```
##### Python 3.x
```terminal
$ bash init_Py3.sh
```

#### Access the Platform in a Browser

Go to [localhost:8080](http://localhost:8080).

##### Supported Browsers

* [Chromium](https://www.chromium.org)
* [Google Chrome](https://www.google.com/chrome/index.html)
* [Microsoft Edge](https://www.microsoft.com/en-us/windows/microsoft-edge)
* [Mozilla Firefox](https://www.mozilla.org/en-US/firefox/)
* [Vivaldi](https://vivaldi.com/)

### Bundle the scripts in case of modifications in the [Digital Environment](https://github.com/levindoneto/IoT-Modelling-Tool/tree/master/public/app/modules/dashboard/digital_environment)

1. Go to the repository's folder on your machine.
2. Go to _scripts/_.
3. In the computer's terminal.
4. Run the right script according to your operating system.

#### Windows

*  It uses **NodeJS**.
```terminal
$ sh bundle_windows.sh
```

#### Linux (Except Ubuntu 16.04)

*  **Node JS** is installed during the execution of the script.
```terminal
$ bash bundle_linux.sh
```

### Deploy the platform using the Firebase hosting

1.  Go to the repository's folder on your machine.
2.  Go to _scripts/_.
3.  In the computer's terminal.
4.  Run the right script according to your operating system.
5.  Select the option `Hosting: Configure and deploy Firebase Hosting sites`.
6.  Fill out the needed information (Google account and type of deployment).
7.  When the process is complete, go to the [Firebase Console](https://console.firebase.google.com/project/iot-mt/hosting/main).
8.  Select the options for the deployed platform.
9.  Press the button _Rollback_.
10.  The status is gonna be changed to _Current_.
11.  The platform will be available on this [link](https://iot-mt.firebaseapp.com).

#### Windows

*  It uses **NodeJS**.
```terminal
$ sh hostDeploy_windows.sh
```

#### Linux

*  **Node JS** is set up during the execution of the script.
```terminal
$ bash hostDeploy_linux.sh
```

### Remove the hosted platform with Firebase

#### Windows

```terminal
$ firebase hosting:disable
```

#### Linux

```terminal
$ sudo firebase hosting:disable
```
