To compile new version of website, execute the following command in the root directory of this repository:
```
conda create --name py2 python=2.7
# On MacOS do: `CONDA_SUBDIR=osx-64 conda create --name py2 python=2.7`
conda activate py2
python jemdoc.py index
```
