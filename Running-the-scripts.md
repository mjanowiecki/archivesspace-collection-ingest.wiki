These scripts, one for each type of ArchivesSpace entity, take data from a completed CSV and create valid JSON records. Then, the script will either `POST` these JSON records to the relevant ArchivesSpace endpoint or save the JSON records to your local filesystem. We use the `argparse` module to enter our decision in the terminal. We also use the `argparse` module to tell the script what our CSV file is named. The CSV file in this example is located in the same folder as our script. So, if we would like to `POST` our JSON records to ArchivesSpace and our CSV is called `collection-10-people.csv`, the terminal command would look something like this:

```
python3 postPeopleAgents.py -file collection-10-people.csv -postRecord True
```

Alternatively, if we don't want to post the JSON records to ArchivesSpace, our input in the terminal might look like this:

```
python3 postPeopleAgents.py -f collection-10-people.csv -p False
```

If you enter `True` to `-postRecord`, the terminal will then prompt you to enter the secret filename for the Production instance of ArchivesSpace. If you want to POST to the development or test instance of your ArchivesSpace site instead, just hit enter without typing anything. Otherwise, type `secretProd` and hit enter.
