Follow these steps:

1. Download and install Anaconda and a virtual Python environment `plotpot-env` (see "Installing" in [README.rst](https://github.com/ahpohl/plotpot/blob/master/README.rst)).
2. Start the "Anaconda Prompt" and activate the `plotpot-env` environment. See the [wiki](https://github.com/ahpohl/plotpot/wiki/Create-a-shortcut-to-plotpot-Python-environment) to create a shortcut on the Desktop for automatic activation.
```
activate plotpot-env 
```
3. Install the "setuptools_scm" package.
```
pip install setuptools_scm
```
4. Download and install a Windows git client such as [GitHub Desktop](https://desktop.github.com/).
5. Clone the [Plotpot git repository](https://github.com/ahpohl/plotpot.git) and change to the `plotpot` directory.
6. Install Plotpot locally for testing.
```
pip install -e . --upgrade
```
7. Commit all changes to git repository.
```
git add .
git commit -m "release to python package index"
```
8. Create git tag with version.
```
python setup.py sdist # make note of automatic version
git tag -a v1.0.x -m "release to python package index"
git config credential.helper store # optional store credentials
git push
git push origin v1.0.x
```
8. Create a .pypirc file in home directory
```
[distutils]
index-servers =
  pypi

[pypi]
repository=https://pypi.python.org/pypi
username=your_username
password=your_password
```
9. Upload the Plotpot source to the PyPI repository.
```
python setup.py sdist upload -r pypi
python setup.py bdist_wheel upload -r pypi
```
10. Install Plotpot from PyPI.
```
pip install plotpot --upgrade
```