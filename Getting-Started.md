# Getting Started

## Prerequisites

The Centero application uses Flutter for its frontend and Firebase for its backend. To build and run the full project locally, begin by installing these tools. We recommend using VSCode's integrated environment with extensions.

1. Install **Flutter** for Web ([Windows](https://docs.flutter.dev/get-started/install/windows/web), [MacOS](https://docs.flutter.dev/get-started/install/macos/web), [Linux](https://docs.flutter.dev/get-started/install/linux)). It is critical to install the Flutter libraries into a folder **outside** of the project (like `C:\Developer\Flutter`). You do not need Android studio to build this project. When prompted, accept the VSCode popup to "Add Flutter to your Path for external terminals". See the footnotes [1,2,3,4].
1. Install **Node.js** ([Node.js Downloads](https://nodejs.org/en/download)). See footnote [1].
1. Install **Firebase** (`npm install -g firebase-tools`). Your Google account is your credentials for accessing Firebase. The command `firebase init` will connect VSCode to the chosen Google account. See footnote [1].
1. Install **Flutterfire** ([Flutter + Firebase Setup](https://firebase.google.com/docs/flutter/setup?platform=web)). Do **not** run `flutterfire configure` as the necessary dependencies are already configured. Locate the `/bin` folder of your FlutterFire installation and add this to your system's PATH variable. See footnotes [1,4].

### Footnotes

[1] You will need to **restart** your terminal and VSCode between each step to allow the editor to access the newly-added tools. This is because newly-added tools to your path are not available until the environment is reloaded.

[2] **Ignore** VSCode prompts to run `dart fix`. The bug-fixing utility should not be run before all libraries are installed.

[3] Building the Flutter frontend on Windows will launch a warning about "installing loose files". You can use `Windows + R` with the path `ms-settings:developers` to temporarily allow Flutter to build the project. Do **not** leave this option enabled since it is a large security vulnerability.

[4] Edit your system's path variable by typing `Windows Key`, searching for `env`, then clicking the `Environment Variables` button in the pop-up menu. Edit the User `PATH` variable by selecting the option in the list, selecting edit, then pasting new folder paths to the end of the list.

## Running the Software

Once these dependencies are installed, you will be able to run the project using the scripts found in `/scripts/`.

1. `/scripts/serve-backend-local.bat` This command will launch the backend in local emulator mode to allow quick development iterations.
1. `/scripts/serve-frontend-local.bat` This command will launch the Flutter application in a web browser for quick testing during development.

Keep in mind that you will need **two** separate terminal windows since the frontend and backend are separate processes.