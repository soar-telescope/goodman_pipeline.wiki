

# Installing on Ubuntu 16.04

1. Download the latest version code from [this site](https://github.com/simontorres/goodman/tree/master/dist). For instance the file [goodman-0.1.tar.gz](https://github.com/simontorres/goodman/blob/master/dist/goodman-0.1.tar.gz)

2. Unpack it using:
    ```shell
    $ tar -xvf goodman-0.1.tar.gz
    ```
   It will create a folder `goodman-0.1`

3. Before attempting a new installation make sure you have installed pip. In particular if you are using a brand new Ubuntu installation.

    ```shell
    $ sudo apt-get install python-setuptools python-dev build-essential.
    $ sudo easy_install pip
    # you will also need...
    $ sudo apt-get install python-gobject-dev
    $ sudo apt-get install python-cairo-dev
    $ sudo apt-get install python-gi-cairo
    $ sudo apt-get install libgtk-3-dev
    $ sudo apt-get install python-tk
    ```

4. Go to the folder and you will find several directories and files:
    ```shell
    $ cd goodman-0.1
    $ ls
    bin  goodman_ccd  goodman_spec  OVERVIEW.md  PKG-INFO  README.md  requirements.txt  setup.py
    ```
  
5.  Install `requirements.txt`
    ```shell
    $ sudo -H pip install -r requirements.txt
    ```
6. Install the program system-wide:
    ```shell
    $ sudo python2.7 setup.py install
    ```

7. Finally get some data and run `redccd` first and then `redspec`
