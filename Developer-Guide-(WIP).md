## Windows

[Chocolatey](https://chocolatey.org/) is required for installing prerequisite packages.

- [Installing Chocolatey](https://chocolatey.org/docs/installation)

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
+ Run `pyenv update` to update list of discoverable Python versions
+ Run  'pyenv install 3.9.0'