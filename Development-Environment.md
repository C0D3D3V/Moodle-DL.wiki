Here you will learn how to set up your development environment so that you are best equipped to participate in the project and search for bugs yourself.

The complete development of the project takes place in [Visual Studio code](https://de.wikipedia.org/wiki/Visual_Studio_Code). I decided to do this because it is one of the most comprehensive open source editors. Furthermore, Visual Studio Code has one of the largest communities. So you will find online support for every problem.

First we [download](https://go.microsoft.com/fwlink/?LinkID=534107) and [install](https://code.visualstudio.com/docs/setup/windows) Visual Studio code. 

Now we want to [install some extensions](https://code.visualstudio.com/docs/editor/extension-gallery) that will help us.
Press `Ctrl+Shift+X`, then search and install the following extensions:
- Python
- Python Docs
- Visual Studio IntelliCode
- Python Path
- MagicPython

It will take a short while but then we are almost ready to start.

Now [open a terminal](https://code.visualstudio.com/docs/editor/integrated-terminal) by pressing ``` Ctrl+` ```. 
Then execute the following commands:

    pip install --user black
    pip install --user flake8
    pip install --user flake8-black


Finally, we want to adjust the settings.
To do so, [open](https://code.visualstudio.com/docs/getstarted/settings#_settings-file-locations) `settings.json` by pressing `Ctrl+Shift+P` and entering `Open Settings (Json)`.
 
Now you can add the following to the inside of the curly brackets, replace any duplicate entries:

    "editor.formatOnSave": true,
    "python.linting.pylintEnabled": false,
    "python.linting.flake8Enabled": true,
    "python.linting.lintOnSave": true,
    "python.linting.flake8Args": [
        "--max-line-length=120",
        "--ignore=E203",
        "--ignore=E266",
        "--ignore=E501",
        "--ignore=W503",
        "--select = B,C,E,F,W,T4,B9",
        "--max-complexity = 18"
    ],
    "python.formatting.provider": "black",
    "python.formatting.blackArgs": [
        "--line-length",
        "120",
        "--target-version",
        "py38",
        "--skip-string-normalization"
    ],
    "editor.rulers": [
        120
    ],


You have done it now you can officially work on the project.



## How do I debug the code.


First you have to open the project folder, Click on File > Open folder.


Open the main.py file in the editor, then press `Ctrl+Shift+D` in the left widow go to the settings file by pressing the gear wheel or by clicking on `"create a launch.json file"`. If you get asked what you want to launch select `python file`. The `launch.json` file should open, replace its content with that:

    {
        "version": "0.2.0",
        "configurations": [
            {
                "name": "Moodle Downloader 2",
                "type": "python",
                "request": "launch",
                "program": "${workspaceFolder}\\main.py",
                "console": "integratedTerminal",
                "cwd": "C:\\Path\\where\\you\\want\\to\\test\\the\\downloader"
            }
        ]
    }

Replace `C:\\Path\\where\\you\\want\\to\\test\\the\\downloader` with the path where you have your `config.json` file for testing. Then save the file.

Then start debugging by pressing [F5], you can then report me any errors.
