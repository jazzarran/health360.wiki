> Install Python
* Download installer @ https://www.python.org/downloads/ (_Note: Ensure Airflow supports the python version first_)<br/><br/>
* Configure Path <br/>
`which python3` <br/>
`vi ~/.bash_profile` <br/>
`alias python='python3'` <br/>
`alias pip='pip3'` <br/>
`PYTHON_PATH="/Library/Frameworks/Python.framework/Versions/3.13/bin/python3"` <br/>
`export PYTHON_PATH` <br/>
`source ~/.bash_profile` <br/><br/>
* `python --version` -- confirm install
> Install Airflow
* `cd ~/Software`<br/>
* `python -m venv airflow-venv`<br/>
