

# Installing on Ubuntu 16.04

1. Download the file [goodman-0.1.tar.gz](https://github.com/simontorres/goodman/blob/master/dist/goodman-0.1.tar.gz)

2. Unpack it using:
    ```shell
    $ tar -xvf goodman-0.1.tar.gz
    ```
   It will create a folder `goodman-0.1`

3. Go to the folder and you will find several directories and files:
    ```shell
    $ cd goodman-0.1
    $ ls
    bin  goodman_ccd  goodman_spec  PKG-INFO  setup.py
    ```
   **Need to add README.md LICENCE... etc**

4. Install the program system-wide:
    ```shell
    $ sudo python2.7 setup.py install
    ```




The problems appear when running the `redspec` pipeline.

First it requires `pygobject` to be installed in order to 
apt-cache search python gobject
  145  `sudo apt-get install python-gobject-dev`
  146  apt-cache search python cairo
  147  `sudo apt-get install python-cairo-dev`
  148  sudo apt-get install python-gobject-cairo
  149  apt-cache search python cairogobject
  150  apt-cache search python cairocffi
  151  sudo apt-get install python-cairocffi
  152  `sudo apt-get install python-gi-cairo`
