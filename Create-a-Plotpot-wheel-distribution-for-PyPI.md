Follow these steps (tested on Windows 10):

1. Download and install Convpot, Anaconda and a virtual Python environment `plotpot-env` (see "Installing" in [README.rst](https://github.com/ahpohl/plotpot/blob/master/README.rst)).
2. Start the Anaconda Prompt and activate the `plotpot-env` environment. See the [wiki](https://github.com/ahpohl/plotpot/wiki/Create-a-shortcut-to-plotpot-env) to create a shortcut on the Desktop for automatic activation.
```
activate plotpot-env 
```
3. Install the `setuptools_scm` package.
```
pip install setuptools_scm
```
4. Download and install a Windows git client such as [GitHub Desktop](https://desktop.github.com/).
5. Clone the [Plotpot git repository](https://github.com/ahpohl/plotpot.git) and change to the `plotpot` directory.
6. Install Plotpot locally for testing.
```
pip install -e . --upgrade
```
7. Create a wheel distribution in the `dist` folder.
```
python setup.py bdist_wheel
```
8. Upload the Potplot wheel to the PyPI repository.
9. Install Potplot from PyPI.
```
pip install potplot
```