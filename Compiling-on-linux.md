## The Basic Steps

1. Install the dependencies:
```shell
sudo apt-get update
sudo apt-get install libfreetype6-dev libportmidi-dev libjpeg-dev python3-setuptools python3-dev python3-numpy
sudo apt-get install libsdl2-dev libsdl2-image-dev libsdl2-mixer-dev libsdl2-ttf-dev 
```

2. Clone the repository in a directory you are happy to work in:
```
git clone https://github.com/pygame-community/pygame-ce.git
```

3. Change into the pygame subdirectory you just created, and build pygame Community Edition:
```
cd pygame-ce
python3 -m buildconfig
python3 -m pip install . --user
```

4. That's it!
