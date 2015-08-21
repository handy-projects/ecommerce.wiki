Welcome to the ecommerce wiki!

Project folder structure

/
/server - contains python tornado app
/client


How to start with python

you need virtualenv
```
$ pip install virtualenv
```

1. Create a virtual environment for a project:
```
$ cd my_project_folder
$ virtualenv venv
```

2. To begin using the virtual environment, it needs to be activated:
```
$ source venv/bin/activate
```

3. Install packages as usual, for example:
```
$ pip install tornado
```

4. Save pip dependencies to file
```
pip freeze > requirements.pip
```

5. If you are done working in the virtual environment for the moment, you can deactivate it:
```
$ deactivate
```