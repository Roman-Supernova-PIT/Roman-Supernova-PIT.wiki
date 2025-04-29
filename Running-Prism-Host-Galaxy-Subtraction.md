* get zip file of project from Massimo Griggio
* set up a virtual environment
    * install `build` from pypi if needed
* in env & in /roman_snpit
* `python -m build`
* `pip install dist/roman_snpit-0.0.0-py3-none-any.whl`
* If this does not add all the requirements defined in `pyproject.toml` (cause you don't know how to use uv), manually add them.
* Install stpsf files https://stpsf.readthedocs.io/en/stable/installation.html#data-install
    * export WEBBPSF_PATH=$HOME/location/of/stpsf-data
* in / run `python test_run.py`