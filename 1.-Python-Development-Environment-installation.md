Python Development environment for FDMS*

In this document we will describe the different tools, settings and strategy used for the development of FDMS transformation rules using Python 3.

Ths document is written based on the Anaconda Python distribution 5.3, Python versions 3.6 and/or 3.7, Pytest 3.8, PyCharm 2018.2.5 (Community Edition).

The different sections of the document are:

* Anaconda: Python Distribution.
* Git: Version Control.
* PyCharm: Integrated Development Environment (IDE).

### 1.1 Anaconda

This section will describe the installation and used components of Anaconda for the Python development in the FDMS project.

At the date the latest version of Python 3 available is Python 3.7.

https://www.anaconda.com/download/



![anaconda download](https://user-images.githubusercontent.com/26038531/48546846-a0e17200-e8c9-11e8-965d-ae376505e90e.JPG)



![anaconda1](https://user-images.githubusercontent.com/26038531/48547457-f407f480-e8ca-11e8-8ad2-c1bd55769fb7.JPG)



![anaconda2](https://user-images.githubusercontent.com/26038531/48547565-39c4bd00-e8cb-11e8-838a-32fc85b3d8b8.JPG)



![anaconda3](https://user-images.githubusercontent.com/26038531/48547645-70023c80-e8cb-11e8-96de-ea78c70a59b5.JPG)



![anaconda4](https://user-images.githubusercontent.com/26038531/48547732-99bb6380-e8cb-11e8-8825-40ff8e6958fa.JPG)



![anaconda5](https://user-images.githubusercontent.com/26038531/48556011-f6764880-e8e2-11e8-8795-7f4050012c32.JPG)

### Anaconda Prompt


By typing:  conda list in the (base) C:\> , it will be shown all the packages that have been installed with the Anaconda distribution.

>conda list

![anaconda prompt](https://user-images.githubusercontent.com/26038531/48556045-1574da80-e8e3-11e8-9282-54a0bc9d771c.JPG)

### 1.2 GitHub: Version Control

At the heart of GitHub is an open source version control system (VCS) called Git. Git is responsible for everything GitHub-related that happens locally on your computer.
For Windows, in order to use Git on the command line, you'll need to download and  install, Git on your computer using this link:

https://git-scm.com/download/win

![git](https://user-images.githubusercontent.com/26038531/48558011-7521b480-e8e8-11e8-901e-7aaaf5fe8393.JPG)

### Setting up GIT

![git1](https://user-images.githubusercontent.com/26038531/48558520-bf576580-e8e9-11e8-9443-fac4efb98576.JPG)

![git editor](https://user-images.githubusercontent.com/26038531/48558631-0e04ff80-e8ea-11e8-85c7-254c90e98b8c.JPG)

![git editor2](https://user-images.githubusercontent.com/26038531/48558703-3856bd00-e8ea-11e8-9429-b696f2134992.JPG)

![git editor3](https://user-images.githubusercontent.com/26038531/48558718-44427f00-e8ea-11e8-9cd1-e8c39793e707.JPG)

![git editor4](https://user-images.githubusercontent.com/26038531/48558734-515f6e00-e8ea-11e8-9c80-c9ce0bfbb2b1.JPG)

![git editor5](https://user-images.githubusercontent.com/26038531/48558750-5ae8d600-e8ea-11e8-90f4-c16e3273cf72.JPG)

![git editor6](https://user-images.githubusercontent.com/26038531/48558763-63411100-e8ea-11e8-9f32-1d586d8cee51.JPG)


![git editor7](https://user-images.githubusercontent.com/26038531/48558785-70f69680-e8ea-11e8-9496-18600aef4ab9.JPG)

### Working with GitHub

![git2](https://user-images.githubusercontent.com/26038531/48558537-caaa9100-e8e9-11e8-8a9f-64193b5fdbfe.JPG)

![git3](https://user-images.githubusercontent.com/26038531/48558558-d72ee980-e8e9-11e8-9872-d4015899feef.JPG)

![git4](https://user-images.githubusercontent.com/26038531/48558570-e150e800-e8e9-11e8-950e-9e00d42c4c75.JPG)

### 1.3 PyCharm: Integrated Development Environment (IDE)

https://www.jetbrains.com/pycharm/download/#section=windows

The Pycharm version to download is the Community version.

![pycharm1](https://user-images.githubusercontent.com/26038531/48556477-5b7e6e00-e8e4-11e8-912d-f156cf09f8c0.JPG)


![pycharm2](https://user-images.githubusercontent.com/26038531/48556504-6cc77a80-e8e4-11e8-8c27-8fad953c9735.JPG)

![pycharm3](https://user-images.githubusercontent.com/26038531/48556515-7650e280-e8e4-11e8-933a-f06b6a699fab.JPG)

![pycharm4](https://user-images.githubusercontent.com/26038531/48556528-7e108700-e8e4-11e8-91d0-5b1470cb14b6.JPG)

![pycharm5](https://user-images.githubusercontent.com/26038531/48556538-8bc60c80-e8e4-11e8-92bb-3a159b4bae95.JPG)

### Get the `anaconda` Prompt running in the PyCharm Terminal.

In PyCharm, File menu, Settings > Tools > Terminal, change the Shell path as following:

`cmd.exe "/K" "C:\python\anaconda\Scripts\activate.bat" "C:\python\anaconda"`

Here we assume that the directory where `anaconda` is installed is C:\python\anaconda, otherwise replace accordingly.

![pycharm](https://user-images.githubusercontent.com/26038531/48631128-30684d00-e9be-11e8-80ae-757d84f99ddb.JPG)

Close the Terminal and reopen it, you will get the Anaconda Prompt.

![pycharm terminal](https://user-images.githubusercontent.com/26038531/48556753-173f9d80-e8e5-11e8-9e29-53496fbde87f.JPG)

### Start Working with Pycharm! :-)

To Start working with Pycharm, you can open one project from the ECFIN/FDMS repository:

Download Zip the branch Staging and unzip it to a local folder in your PC, lets say to:
`C:\files\gitrepo`

![branch](https://user-images.githubusercontent.com/26038531/49525651-838f3a80-f8ae-11e8-9879-98d75454dac4.JPG)

![download zip](https://user-images.githubusercontent.com/26038531/49525550-4d51bb00-f8ae-11e8-9e48-43e695c6cb51.JPG)

Then you will get all the files in the directory:

`C:\files\gitrepo\FDMS-staging`

In PyCharm, then, open the directory that you just created e.g C:\gitrepo\FDMS-staging. Once, it appears in the project window, right-click and select the option 'Open in Terminal'. This will open the terminal of PyCharm in the folder of the project just created. Once there, in order to see the example code, open in PyCharm the file: 
`FDMS-staging\fdms\tests\test_country_calculations`

In order to test this code, write:

> pytest

in the PyCharm terminal.

If the path of the test_country_calculations file appears in the PyCharm terminal the installation of PyCharm together with Anaconda is succesful!.

![pytest test](https://user-images.githubusercontent.com/26038531/49526698-ab7f9d80-f8b0-11e8-85ff-964ffac545e2.JPG)

In the next chapters, we will learn more about the Git repository, working, debugging and pytest(ing) with the python code. The fun just starts!!!