PyCharm: Integrated Development Environment (IDE)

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