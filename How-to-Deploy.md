### Requirements for the operating system Windows
* [NPM](https://www.npmjs.com/get-npm)
* [Python](https://www.python.org/downloads)
* [Git](http://gitforwindows.org)

### Get the Repository

#### By Cloning the Github Repository

In the computer's terminal
```terminal
$ git clone https://github.com/levindoneto/IoT-Modelling-Tool.git
```

#### By Downloading the ZIP file

In this [page](https://github.com/levindoneto/IoT-Modelling-Tool)

1. Click _Clone or download_
2. Click _Download ZIP_

### Run the platform
#### Create the Local Server
1. Go to the repository's folder on your machine
2. Go to _scripts/_
3. In the computer's terminal
4. Run the script which matches with your configurations (initIoT-MT_<YOUR_OS>-Python<PYTHON_VERSION>.sh)
#### Windows
##### Requirement
*  [CygWin](https://cygwin.com/install.html) or [GitHub for Windows](https://desktop.github.com) (Double-click on the scripts for running them).

##### Python 2 or Superior
```terminal
$ sh init_Py2.sh
```
##### Python 3 or Superior
```terminal
$ sh init_Py3.sh
```
#### Linux

*  **Python** is by default already installed in the operating system Linux.

##### Python 2 or Superior
```terminal
$ ./init_Py2.sh
```
##### Python 3 or Superior
```terminal
$ ./init_Py3.sh
```

#### Access the Platform in a Browser

Go to [localhost:8080](http://localhost:8080)

##### Supported Browsers

* [Chromium](https://www.chromium.org)
* [Google Chrome](https://www.google.com/chrome/index.html)
* [Microsoft Edge](https://www.microsoft.com/en-us/windows/microsoft-edge)
* [Mozilla Firefox](https://www.mozilla.org/en-US/firefox/)

### Bundle the Scripts in Case of Modifications in the [Digital Environment](https://github.com/levindoneto/IoT-Modelling-Tool/tree/master/public/app/modules/dashboard/digital_environment)

1. Go to the repository's folder on your machine
2. Go to _scripts/_
3. In the computer's terminal
4. Run the following script

#### Windows

*  It uses **npm**.
```terminal
$ sh bundle_windows.sh
```

#### Linux

*  **npm** is installed via `sudo-apt get install npm`.
```terminal
$ ./bundle_linux.sh
```

### Deploy the platform using the Firebase hosting

1. Go to the repository's folder on your machine
2. Go to _scripts/_
3. In the computer's terminal
4. Run the following script

#### Windows

*  It uses **npm**.
```terminal
$ sh hostDeploy_windows.sh
```

#### Linux

*  **npm** is installed via `sudo-apt get install npm`.
```terminal
$ ./hostDeploy_linux.sh
```