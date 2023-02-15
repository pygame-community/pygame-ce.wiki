## The Basic Steps

1. Install [Homebrew](https://brew.sh/) if you don't already have it:
    ```
    /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
    ```

2. Install the pygame-ce dependencies with Homebrew:
    ```
    brew install sdl2 sdl2_image sdl2_mixer sdl2_ttf pkg-config portmidi
    ```

3. Clone and install pygame-ce from source:
    ```
    python3 -m pip install git+https://github.com/pygame-community/pygame-ce.git
    ```

4. That's it!
