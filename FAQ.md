Error:
```
$ python app.py 
Traceback (most recent call last):
  File "app.py", line 12, in <module>
    import momoko
  File "/Users/grievoushead/Projects/ecommerce/src/server/env/lib/python2.7/site-packages/momoko/__init__.py", line 12, in <module>
    import psycopg2
  File "/Users/grievoushead/Projects/ecommerce/src/server/env/lib/python2.7/site-packages/psycopg2/__init__.py", line 50, in <module>
    from psycopg2._psycopg import BINARY, NUMBER, STRING, DATETIME, ROWID
ImportError: dlopen(/Users/grievoushead/Projects/ecommerce/src/server/env/lib/python2.7/site-packages/psycopg2/_psycopg.so, 2): Library not loaded: libssl.1.0.0.dylib
  Referenced from: /Users/grievoushead/Projects/ecommerce/src/server/env/lib/python2.7/site-packages/psycopg2/_psycopg.so
  Reason: image not found
```

Solution:
check PostgreSql version:
```psql --version```
psql (PostgreSQL) 9.3.4

install openssql and set env var(probably not needed)
```
brew install openssl

export DYLD_LIBRARY_PATH=/usr/local/Cellar/openssl/1.0.1/lib
```

Solver:
You need to replace the /usr/lib/libpq.5.dylib library because its version is too old.
Here's my solution to this problem:
```
$ sudo mv /usr/lib/libpq.5.dylib /usr/lib/libpq.5.dylib.old  
$ sudo ln -s /Library/PostgreSQL/9.4/lib/libpq.5.dylib /usr/lib
```