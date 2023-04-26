To run these scripts against your ArchivesSpace API, you must have two files in the directory with your scripts. These files are `secret.py` and `secretProd.py`. Each will have the following five variables, one for your test/development site and one for your production site.

```python
baseURL = “yourarchivesspace.com”
user = “username”
password = “password”
repository = “4”
verify = False
```