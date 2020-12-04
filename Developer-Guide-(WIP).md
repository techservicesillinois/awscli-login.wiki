## Windows

#### C++ Build Tools

+ Microsoft C++ Build Tools is required. 
  + Run `pip install --upgrade setuptools`
  + Download and install the build tools [here](https://visualstudio.microsoft.com/visual-cpp-build-tools/).
  + After the installation Visual Studio Installer should open and present some options. 
  + Select C++ build tools and ensure the latest versions of MSVCv142 - VS 2019 C++ x64/x86 build tools and Windows 10 SDK are checked.
  + Click install
  + Reboot after install is complete.
+ Note: Details on installing and configuring C++ tools on Windows can be found [here](https://wiki.python.org/moin/WindowsCompilers).

[Chocolatey](https://chocolatey.org/) package manager is required for installing prerequisite packages.
+ [Installing Chocolatey](https://chocolatey.org/docs/installation)

#### After Installing Chocolatey
+ Install pyenv-win
  ```
  choco install pyenv-win
  ```
+ Install GnuWin32 CoreUtils for Windows (requires admin privelges)
  ```
   choco install gnuwin32-coreutils.install
  ```
+ You may need to add `C:\Program Files (x86)\GnuWin32\bin` to your user path
+ Restart your shell to pick up new PATH additions

#### Install Python versions with Pyenv
+ Run `pyenv update` to update list of discoverable Python versions
+ Run `pyenv install 3.5.4`
+ Run `pyenv install 3.9.0`