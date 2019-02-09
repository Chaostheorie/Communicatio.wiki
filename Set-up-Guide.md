The project is using [Python 3](https://www.python.org/download/releases/3.0/) and you need a valid installation of this. For the installation for you operation system we recommend the official website.<br>
After you have installed this you need pip3 to install the dependencies for the project.
<br>`pip3 install -r requeriments.txt` <br>
Note: if you have a problem with dependencies you must run each modul at once  
<br>After this step you must setup [Elasticsearch](https://www.elastic.co/guide/en/elasticsearch/reference/current/deb.html) for your system. 
<br>Note: You need to start elasticsearch and not only install it
<br>Run the main.py.
<br>`python3 main.py`
<br>You are now ready but if you let this server run online change the password of the admin user and the session key. 
<br>Troubleshooting:
<br>- Sometimes the database is not created and sqlite3 can't find it. In this Case it's enough to create a blanc file with the name. Example for most Linux Distributions:<br>`ţouch /locationoftheapp/Communicatio/app/static/database/VKS_main.sqlite`