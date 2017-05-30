

# Installing on Ubuntu 16.04

0. You might need to install `git` first. GIT is the Version Control Software that we are using to develop the Goodman Pipeline along with the GitHub.com site where all the code is permanently stored. Is free and can be accessed at all times.
    ```shell
    $ sudo apt-get install git
    ```
    
1. Clone the latest stable version of the pipeline from [GitHub](https://github.com/soar-telescope/goodman)
    ```shell
    $ git clone https://github.com/soar-telescope/goodman.git
    ```

2. Go to the folder and you will find several directories and files:
    ```shell
    $ ls
    bin  dist  docs  goodman_ccd  goodman_spec  LICENSE  MANIFEST  OVERVIEW.md  README.md  requirements.txt  setup.py

    ```

3. Before attempting a new installation make sure you have installed pip. In particular if you are using a brand new Ubuntu installation.

    ```shell
    $ sudo apt-get install python-setuptools python-dev build-essential
    $ sudo easy_install pip
    # you will also need...
    $ sudo apt-get install python-gobject-dev
    $ sudo apt-get install python-cairo-dev
    $ sudo apt-get install python-gi-cairo
    $ sudo apt-get install libgtk-3-dev
    $ sudo apt-get install python-tk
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
