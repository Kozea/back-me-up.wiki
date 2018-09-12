Back-me-up eases Borg backups management by creating, syncing and extracting files and database (SQLite and PostgreSQL) backups. Each action has a dedicated script.

# Installation

## Requirements
* bash
* [borgbackup](https://github.com/borgbackup/borg)

Optional: 
* sqlite3
* pg_dump
* [rclone](https://github.com/ncw/rclone)

## From source
```bash
git clone git@github.com:Kozea/back-me-up.git
```


# Configuration

All configuration files are in bash.
The commands used in the scripts are stored in `shared.sh` and can be overridden in the configuration file.

## make-backup.sh

### Usage

```bash
./make-backup.sh -c configfile
```

### Configuration

For example:

Used to encrypt the borg repository. If not specified, the repository is not encrypted.

```bash
export BORG_PASSPHRASE="superpassphrase"
```

Location of the borg repository.
```bash
BORGREPO="/path/to/borg/repo"
```
The prune option wanted for borg. Here two days of backup are kept.
[Documentation for prune configuration](https://borgbackup.readthedocs.io/en/stable/usage/prune.html#borg-prune)
```bash
PRUNE_OPT="--keep-within=2d"
```

It is possible to define a function called before or after the backup creation. If not specified, nothing particular is done.
```bash
function before_backup {
    # some stuff to perform before backup starts
    echo "${BLUE}Before backup${NC}"
}

function after_backup {
    # some stuff to perform when backup are done
    echo "${BLUE}After backup${NC}"
}
```

The files and repositories to save are listed in the `FILES` array.
```bash
typeset -A FILES
FILES=(
    [0]="file.txt"
    [1]="file.sqlite"
    [2]="/path/to/some/directory"
)
```

SQLite databases should not be listed in the `FILES` array, as they may be corrupted if used while copied. They should be listed in the `SQLITEDB` array instead, where they are saved using the `.backup` function of SQLite. The key is the name of the database output file that will be stored at the root of the Borg repository.
```bash
typeset -A SQLITEDB
SQLITEDB=(
    [save_file.sqlite]="db.sqlite"
)
```

The PostgreSQL databases to save are stored in the `POSTGRESDB` array. As the SQLite databases, the key is the name of the output file that will be stored at the root of the Borg repository.
The value is the parameters given to the *pg_restore* command.
```bash
typeset -A POSTGRESDB
POSTGRESDB=(
    [save_file.sql]="--schema-only -Fc database_name"
    [other_save_file.sql]="--data-only --exclude-schema=data -Fc database_name"
)
```

## sync-backup.sh

### Usage

```bash
./sync-backup.sh -c configfile
```

### Configuration

[rclone](https://github.com/ncw/rclone) is used to sync backup, but it is optional.

For example:

The rclone repositories are listed in the `RCLONE_REPOS` array.
[Documentation of rclone configuration](https://rclone.org/docs/)
```bash
typeset -A RCLONE_REPOS
RCLONE_REPOS=(
    [0]="rclone_name ftp host toto.host.fr user totouser pass totopwd"
)
```

rclone sync actions are listed in an array like this one.
*local_path* is the path of the repository (or file) to sync on the *remote* server.
```bash
typeset -A RCLONE_SYNC
RCLONE_SYNC=(
    [0]="local_path remote:/path"
)
```

Other options to sync can be specified in a sync function, which is optional.
```bash
function sync {
    # sync actions
    echo -e "${BLUE}Sync${NC}"
}
```

It is possible to define function to apply after the backup are synced. If not specified, nothing particular is done.
```bash
function after_sync {
    # some stuff to perform when sync is done
    echo -e "${BLUE}After sync${NC}"
}
```

## extract-backup.sh

### Usage

```bash
./extract-backup.sh -c configfile -t target_name
```

### Configuration

For example:

It is possible to define a function called before or after the backups extraction. If not specified, nothing particular is done.
```bash
function before_extract {
    # some stuff to perform before extract starts
    echo -e "${BLUE}Before extract${NC}"
}

function after_extract {
    # some stuff to perform when extract is done
    echo -e "${BLUE}After extract${NC}"
}
```

The `target_name` parameter corresponds to the prefix of the variables used during the extraction part.

For example:

Passphrases correspond to the `BORG_PASSPHRASE` of the Borg repository. If no passphrase has been used during the creation of the backup, there is no need to specied a passphrase here.
```bash
TARGET1_PASSPHRASE="superpassphrase"
TARGET2_PASSPHRASE="superpassphrase"
TARGET3_PASSPHRASE="superpassphrase"
```

Path to the Borg repository.
```bash
TARGET1_ARCHIVES_LOCATION="/path/where/backup/are/stored"
```

Path to the target repository where the backups are extracted.
```bash
TARGET1_EXTRACT_PATH="/path/where/backup/are/extracted"
```

The backups to extract are store in an array like this one.
```bash
typeset -A TARGET1_ARCHIVES_TO_EXTRACT
TARGET1_ARCHIVES_TO_EXTRACT=(
    [0]="archive-to-extract"
    [1]="other-archive-to-extract"
)
```

The instructions used to restore things from the extracted backup have to be defined in a function. This is optional.
```bash
function TARGET1_restore {
    # some stuff to restore database
    echo -e "${BLUE}Restore${NC}"
}
```