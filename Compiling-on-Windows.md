## The Basic Steps

1. Clone/Checkout pygame-ce from github.
2. Install [Visual Studio Build tools](https://aka.ms/vs/17/release/vs_buildtools.exe). Make sure you Install the "Desktop Development with C++" option (including optional components) to get the latest Visual Studio C compiler. See:

    ![image](https://user-images.githubusercontent.com/13382426/218837639-7322f636-a771-4be7-bba3-effca3f1e774.png)


3. Open a "Developer Command Prompt":
    
    ![image](https://user-images.githubusercontent.com/13382426/218819077-fa27f231-e526-49e5-8e0a-42c0dc714883.png)

4. `cd` into the pygame-ce directory on your PC.
5. enter the following commands: 
```cmd
set DISTUTILS_USE_SDK=1
set MSSdk=1
python -m buildconfig --download
pip install .
```

6. It should look a bit like this when it starts going:

    ![image](https://user-images.githubusercontent.com/13382426/218819825-d5e0f4f2-7318-4c97-8b42-a03fb99fd874.png)
