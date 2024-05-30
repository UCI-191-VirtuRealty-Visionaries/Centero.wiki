# Getting Started

## Prerequisites

The Centero application uses Flutter for its frontend and Firebase for its backend. To build and run the full project locally, begin by installing these tools. We recommend using VSCode's integrated environment with extensions.

1. **Install Flutter for Web ([Windows](https://docs.flutter.dev/get-started/install/windows/web), [MacOS](https://docs.flutter.dev/get-started/install/macos/web), [Linux](https://docs.flutter.dev/get-started/install/linux))**
\
It is critical to install the Flutter libraries into a folder **outside** of the project (like `C:\Developer\Flutter`). You do not need Android studio to build this project. When prompted, accept the VSCode pop-up to "Add Flutter to your Path for external terminals".
\
See footnotes [1,2,3,4].

1. **Install Node.js ([Node.js Downloads](https://nodejs.org/en/download))**
\
See footnote [1].

1. **Install Firebase (`npm install -g firebase-tools`)** \
Your Google account is your credentials for accessing Firebase. The command `firebase init` will connect VSCode to the chosen Google account. \
See footnote [1].

1. **Install Flutterfire ([Flutter + Firebase Setup](https://firebase.google.com/docs/flutter/setup?platform=web))**
\
Do **not** run `flutterfire configure` as the necessary dependencies are already configured. Add `C:\Users\<YOUR_USER>\AppData\Local\Pub\Cache\bin` to your user PATH variable.
\
See footnotes [1,4].

#### Footnotes

1. You will need to **restart** your terminal and VSCode between each step to allow the editor to access the newly-added tools. This is because newly-added tools to your path are not available until the environment is reloaded.
2. **Ignore** VSCode prompts to run `dart fix`. The bug-fixing utility should not be run before all libraries are installed.
3. Building the Flutter frontend on Windows will launch a **warning** about "installing loose files". You can use `Windows + R` with the path `ms-settings:developers` to temporarily allow Flutter to build the project. Do **not** leave this option enabled since it is a large security vulnerability.
4. Edit your user's **path** variable by typing `Windows Key`, searching for `env`, then clicking the `Environment Variables` button in the pop-up menu. Edit the User `Path` variable by selecting the option in the list, selecting edit, then pasting new folder paths to the end of the list.

## Running the Software

Once these dependencies are installed, you will be able to run the project using the scripts found in `/scripts/`.

First, begin by installing the required dependencies.

1. **`/scripts/initialize-first-time.bat`** \
This command will install the libraries for both the backend and frontend. \
See footnotes [1,2].

Once the script runs to completion, you will be able to run the code.

1. **`/scripts/emulate-backend.bat`** \
This command will launch the backend in local emulator mode to allow quick development iterations. \
See footnotes [1,2,3].

1. **`/scripts/emulate-frontend.bat`** \
This command will launch the Flutter application in a web browser for rapid iteration during development and connect it to the local emulation of the backend. \
See footnotes [1,2,4].

Keep in mind that you will need **two** separate terminal windows since the frontend and backend are separate processes.

#### Footnotes

1. There are two ways to run scripts. The simple way is to open the `/scripts/` folder in a normal File Explorer window and run the scripts similar to a normal application. \
The more flexible way is to run them through the the VSCode Terminal window. The scripts assume that they have been run from the `/scripts/` folder, so you will need to first run `cd scripts` to move into the `/scripts/` folder before running the desired script using `./<script-name>.bat`.

2. It is recommended to use PowerShell instead of the legacy Command Prompt terminal. You can open a PowerShell window by searching for the application `powershell`. In VSCode, you can open a new PowerShell window by locating the '+' icon in the Terminal panel and using the dropdown to select 'PowerShell'. If your terminal window throws an error about not being able to find a script, try switching to PowerShell.

3. The Firebase Authentication emulator will open an additional terminal window running Java. When shutting down the backend, be sure to close this window as well.

4. If you encounter a JSONObject error when running the frontend, try running `flutter pub upgrade`.