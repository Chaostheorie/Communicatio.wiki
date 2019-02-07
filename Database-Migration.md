For database migrations the Project is providing a preset for [Flask Migrate](https://flask-migrate.readthedocs.io/en/latest/). 
With `flask db init` you can create the migrations folder. With `flask db migrate` you can than create the scripts for the migrations and with this enabled, every time you start the main.py the `__init__.py` of app will trigger a `flask db upgrade` subcommand and migrate the newest changes to the migrations folder. 

Note: If you won't make this no upgrade will happen at the run of `__init__.py`