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
> Install / Start Airflow
* `cd ~/Software`<br/>
* `python -m venv airflow-venv`<br/>
* `pip install apache-airflow`<br/>
* `airflow db migrate`<br/>
* `airflow users create --username admin --password admin --firstname admin --lastname admin --role Admin --email admin@example.org`<br/>
* `airflow users list`<br/>
* `airflow webserver -p 8080 -D & airflow scheduler -D &`<br/>
* Validate access @ http://localhost:8080/home
> Stop / Uninstall Airflow
* `ps aux | grep airflow`<br/>
* `kill $(ps aux | grep airflow | awk '{print $2}')`
* `cat airflow-scheduler.pid | xargs kill` -- incase above stmt is not killing the scheduler<br/><br/>
* `pip uninstall apache-airflow`<br/> 
*  Ensure the `~/airflow` containing the db/logs/config is also deleted<br/> 




