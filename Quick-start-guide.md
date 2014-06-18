# WikiDAT quick start guide
The purpose of this document is to provide concise information to start using WikiDAT, focusing on a simple example to understand the basic execution procedure and configuration parameters.

More detailed information can be found in the [WikiDAT comprehensive user guide]

## Program execution

The example `config.ini` file provided in the `WikiDAT/wikidat` directory includes some default options that you can use to test your local installation of WikiDAT. This version obtains the complete dump with revision history of `scowiki`, verifies the integrity of downloaded files and finally loads extracted information in a local database with name `scowiki_20140527`. It only uses one worker process for each type of element (one for pages, one for revisions) and only one ETL line (as there is only a single dump file to be extracted).

In addition, this example file contains dummy values for the user and password to connect to your local database. Therefore, **you must provide a valid user name and password** in these files before running the test, or the program will complain about invalid parameters to connect to the database.

Once a valid user and password for your local database is provided, to execute the program type:

        WikiDAT/wikidat$ python main.py

To customize the execution of WikiDAT to your own needs, it is recommended to create a separate _.ini_ file, copying the example `config.ini` file with a different name, for instance `config_local.ini`. To use this new file, we let the program know where to look up for the new configuration with the `-c` or `--config_file` command-line option:

        WikiDAT/wikidat$ python main.py --config_file config_local.ini

Please, refer to the following section to learn more about the different configuration options available in WikiDAT.

## Understanding the configuration file

You can always refer to the [latest version](https://github.com/glimmerphoenix/WikiDAT/blob/master/wikidat/config.ini) of the example configuration file to obtain a list of accepted parameters in WikiDAT.

The parameters are organized in three different _sections_:
### General
Parameters affecting general features.

### Database
Parameters affecting database-related features.

### ETL
Parameters affecting the Extract-Transform-Load process.

## Understanding the ETL process(es)