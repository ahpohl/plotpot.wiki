Follow these instructions (tested on Windows 7):

1. Right click on Desktop -> New -> Shortcut
2. Enter Destination ``%WINDIR%\system32\cmd.exe "/K" %USERPROFILE%\AppData\Local\Continuum\Anaconda3\Scripts\activate.bat plotpot-env``

![Destination](https://github.com/ahpohl/plotpot/blob/master/resources/New_shortcut_destination.png)

3. Enter Name ``plotpot-env``

![Name](https://github.com/ahpohl/plotpot/blob/master/resources/New_shortcut_name.png)

4. Right click on plotpot-env shortcut -> properties
    1. Enter Start in ``%USERPROFILE%\AppData\Local\Continuum\Anaconda3\envs\plotpot-env\Lib\site-packages\plotpot-sample`` for the provided battery samples or the location of your own battery files, e.g. ``%USERPROFILE%\Documents``
    2. Enter Comment ``Plotpot Environment``

![Properties](https://github.com/ahpohl/plotpot/blob/master/resources/New_shortcut_proprties.png)

5. Click on new shortcut and type ``plotpot``

![Anaconda Prompt](https://github.com/ahpohl/plotpot/blob/master/resources/Anaconda_prompt_plotpot-env.png)

