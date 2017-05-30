# Installing on Centos 7

**I'm assuming that python2.7 is already installed**

0. You might need to install `git` first. GIT is the Version Control Software that we are using to develop the Goodman Pipeline along with the GitHub.com site where all the code is permanently stored. Is free and can be accessed at all times.
    ```shell
    $ sudo yum install git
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

6. Now that you have everything do this.
    ```shell
    python setup.py install
    ```
7. This package include two tools: 
  1. `redccd` Does Standard CCD reduction 
  2. `redspec` Does spectroscopic extraction and wavelength calibration
    

You can type from anywhere. `-h and --help` arguments are available in both.
[[img/redccd-help-small.png]]
[[img/redspec-help.png]]