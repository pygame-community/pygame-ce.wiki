## The Basic Steps

1. Clone/Checkout pygame-ce from github.
2. Install [Visual Studio Build tools](https://aka.ms/vs/17/release/vs_buildtools.exe)
3. Open a "Developer Command Prompt"
4. `cd` into the pygame-ce directory on your PC.
5. enter the following commands: 
```cmd
set DISTUTILS_USE_SDK=1
set MSSdk=1
python -m buildconfig --download
pip install .
```