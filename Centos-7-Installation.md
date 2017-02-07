# Installing on Centos 7

**I'm assuming that python2.7 is already installed**

1. Download the latest version code from [this site](https://github.com/simontorres/goodman/tree/master/dist). For instance the file [goodman-0.1.tar.gz](https://github.com/simontorres/goodman/blob/master/dist/goodman-0.1.tar.gz)

2. Unpack it using:
    ```shell
    $ tar -xvf goodman-0.1.tar.gz
    ```
   It will create a folder `goodman-0.1`

3. If it is a brand new installation you will need to install pip and python devel
    ```shell
    # First you need to install the EPEL repostory
    $ yum -y install epel-release
    # Then update the database with
    $ yum -y update # This takes a while
    # And Finally install pip
    $ yum -y install python-pip
    # Upgrade pip
    $ pip install --upgrade pip
    # Install python-devel
    $ yum install python-devel
    ```
4. Install requirements
    ```shell
    $ pip install -r requirements.txt
    ```
5. Install Tkinter
    ```shell
    $ yum install tkinter
    ```

6. Now go to the folder `goodman-0.1` (in this example) and install the code
    ```shell
    python setup.py install
    ```
7. This package include two tools: 
  1. `redccd` Does Standard CCD reduction 
  2. `redspec` Does spectrocopic extraction and _interactive_ wavelength calibration
    

You can type from anywhere. `-h and --help` arguments are available in both.
[[img/redccd-help-small.png]]
[[img/redspec-help.png]]