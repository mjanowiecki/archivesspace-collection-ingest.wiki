To run these scripts against your ArchivesSpace API, you must have two files in the directory with your scripts. These files are `secret.py` and `secretProd.py`. Each will have the following five variables, one for your development/test instance of ArchivesSpace  and one for your production site.

Be sure to add these scripts to your `.gitignore` file in order to avoid uploading your password to a public repository like [GitHub](https://github.com/).

```python
baseURL = 'yourarchivesspace.com'
user = 'username'
password = 'password'
repository = '4'
verify = False
```
