# WikiDAT quick start guide
The purpose of this document is to provide concise information to start using WikiDAT, focusing on a simple example to understand the basic execution procedure and configuration parameters.

More detailed information can be found in the [Comprehensive user guide](https://github.com/glimmerphoenix/WikiDAT/wiki/Comprehensive-user-guide).

## Program execution

The example `config.ini` file provided in the `WikiDAT/wikidat` directory includes some default options that you can use to test your local installation of WikiDAT. This version obtains the complete dump with revision history of `scowiki`, verifies the integrity of downloaded files and finally loads extracted information in a local database with name `scowiki_20140527`. This example only uses _one worker process_ for each type of element (one worker for pages, another worker for revisions) and _only one ETL line_ (as there is only a single dump file to be extracted). Please, read section "Understanding the ETL process(es)" below for additional details on how to parallelize data extraction.

In addition, this example file contains dummy values for the user and password to connect to your local database. Therefore, you must edit these two fields and **provide a valid user name and password** before running the test, or the program will complain about invalid parameters to connect to your local database.

Once a valid user and password for your local database is provided, open a commandline terminal, go to the Wikidat/wikidat directory and execute the program:

        user@host:somepath/WikiDAT/wikidat$ python main.py

To customize the execution of WikiDAT for your own needs, it is recommended to create a separate _.ini_ file. You can achive this copying the template from the example `config.ini` file and providing a different file name, for instance `config_local.ini`. To use this new file, we must let the program know where to look up for the new configuration with the `-c` or `--config_file` command-line option:

        WikiDAT/wikidat$ python main.py --config_file config_local.ini

Please, refer to the following sections to learn more about the different configuration options available in WikiDAT.

## Understanding the configuration file

You can always refer to the [latest version](https://github.com/glimmerphoenix/WikiDAT/blob/master/wikidat/config.ini) of the example configuration file to obtain a list of accepted parameters in WikiDAT.

The parameters are organized in three different _sections_:

### General
Parameters affecting general features.
* **lang** (String): Target Wikipedia project to be processed, as specified in http://dumps.wikimedia.org. For example, `enwiki`, `dewiki` or `eswiki` are valid project names.
* **date** (YYYYMMDD): Date of the dump to be processed (must be a valid date, listed in the mirror site and already created). Alternatively, the value `latest` will try to download the latest available dump.
* **mirror** (URL): Mirror site from which dump files will be downloaded.
* **donwload_files** (Boolean): If true, database dump files will be downloaded. Otherwise, the program will try to process dump files already retrieved and stored in a local directory (see next option).
* **dumps_dir** (Path): Absolute or relative path to the local directory in which the dump files for this language have already been stored. If the previous option is _True_ this value will be skipped.

### Database
Parameters affecting database-related features.
* **host** (Hostname): Name of the host in which the local database is running.
* **port** (Port num.): Port to connect to the local database.
* **db_engine** (Engine name): Name of the database engine for the tables that will store extracted information. Recommended values are `MyISAM` for _MySQL_ database and `ARIA` for _MariaDB_.
* **db_user** (User name): Valid user name to connect to database. The user must have privileges for database and table creation.
* **db_passw** (Password): Password for this user to connect to the local database.

### ETL:RevHistory
Parameters affecting the Extract-Transform-Load process for full revision history dumps.

* **etl_lines** (Positive Integer): Number of ETL processing lines to be created. See next section to understand the structure of the ETL process and how it is parallelized.
* **page_fan** (Positive Integer): Number of worker processes to handle extracted `page` elements.
* **rev_fan** (Positive Integer): Number of worker processes to handle extracted `revision` elements.
* **page_cache_size** (Positive Integer): Number of rows that will be stored with `page` information in a temporal file before it is uploaded to the local database.
* **rev_cache_size** (Positive Integer): Number of rows that will be stored with `revision` (and revision hash) information in temporal files before they are uploaded to the local database.
* **base_ports** (List of port numbers): Port numbers for the data communication sockets created with ZeroMQ. **At least one port number must be provided for each ETL line**
* **control_ports** (List of port numbers): Port numbers for command sockets created with ZermMQ. **At least one port number must be provided for each ETL line** (avoid overlapping with base ports specified above).
* **detect_FA** (Boolean): If `True`, revisions corresponding to featured articles (containing the FA template in that language) will be detected.
* **detect_FLIST** (Boolean): If `True`, revisions corresponding to featured lists (containing the FLIST template in that language) will be detected.
* **detect_GA** (Boolean): If `True`, revisions corresponding to good articles (containing the GA template in that language) will be detected.

### ETL:RevMeta
Parameters affecting the Extract-Transform-Load process for metadata revision history dumps.

**NOT IMPLEMENTED YET**

### ETL:PagesLogging
Parameters affecting the Extract-Transform-Load process for dumps containing records of administrative events (`logging` table in MediaWiki). Since `pages-logging` dump files are not split in different chunks for any language, we cannot set up more than a single ETL process in this case. Hence, the only parallelization level available is using more workers to process `logitem` elements (data units stored in these kind of files):

* **log_fan** (Positive Integer): Number of worker processes to handle extracted `logitem` elements.
* **log_cache_size** (Positive Integer): Number of rows that will be stored with `logitem` information in a temporal file before it is uploaded to the local database.

## Understanding the ETL process(es)