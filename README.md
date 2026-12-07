# AirBnB_clone_v2

**The second stage of the ALX Software Engineering AirBnB clone: the command-line backend gains a MySQL database engine (SQLAlchemy ORM), Flask web routes, and Fabric deployment scripts for the static front end.**

## What it does

- Keeps the `console.py` command interpreter and `FileStorage` engine from the first stage.
- Adds `DBStorage`, a SQLAlchemy engine for MySQL. The engine is chosen at import time from `HBNB_TYPE_STORAGE`.
- Maps the models (`State`, `City`, `User`, `Place`, `Review`, `Amenity`) to the tables `states`, `cities`, `users`, `places`, `reviews`, `amenities` and the `place_amenity` link table.
- Serves HTML from the models with Flask (`web_flask/`).
- Packages and deploys `web_static/` to web servers with Fabric, and provides an nginx setup script and a Puppet manifest.

## Project layout

| Path | Description |
|------|-------------|
| `console.py` | Command interpreter (`HBNBCommand`) |
| `models/` | `BaseModel` and the `User`, `State`, `City`, `Place`, `Amenity`, `Review` classes |
| `models/engine/file_storage.py` | JSON file storage engine |
| `models/engine/db_storage.py` | SQLAlchemy / MySQL storage engine |
| `tests/` | `unittest` suites for the models, console and both engines |
| `setup_mysql_dev.sql`, `setup_mysql_test.sql` | Create the dev and test MySQL databases and users |
| `web_static/` | Static HTML/CSS prototype (`0-index.html` to `8-index.html`, `100-index.html` to `103-index.html`) |
| `web_flask/` | Flask apps, one per task (`0-hello_route.py` to `10-hbnb_filters.py`, `100-hbnb.py`) with templates and static files |
| `0-setup_web_static.sh` | Installs nginx and creates the `/data/web_static` folder structure |
| `1-pack_web_static.py` | Fabric `do_pack`: builds `versions/web_static_<timestamp>.tgz` |
| `2-do_deploy_web_static.py` | Fabric `do_deploy`: uploads and unpacks an archive on the servers |
| `3-deploy_web_static.py` | Fabric `deploy`: pack, then deploy |
| `100-clean_web_static.py` | Fabric `do_clean`: removes out-of-date archives and releases |
| `101-setup_web_static.pp` | Puppet manifest for the web server setup |

## Console commands

| Command | Description |
|---------|-------------|
| `create <class> <key>=<value> ...` | Create an instance with optional attributes (string values in double quotes, `_` becomes a space) |
| `show <class> <id>` | Print one instance |
| `destroy <class> <id>` | Delete an instance |
| `all [<class>]` | List all instances, optionally of one class |
| `update <class> <id> <attribute> "<value>"` | Set or update an attribute |
| `help`, `quit`, `EOF` | Help and exit |

## Configuration

The code reads these environment variables:

| Variable | Used by | Meaning |
|----------|---------|---------|
| `HBNB_TYPE_STORAGE` | `models/__init__.py`, `models/engine/` | `db` selects `DBStorage`, anything else selects `FileStorage` |
| `HBNB_MYSQL_USER` | `DBStorage` | MySQL user, e.g. `<user>` |
| `HBNB_MYSQL_PWD` | `DBStorage` | MySQL password, e.g. `<password>` |
| `HBNB_MYSQL_HOST` | `DBStorage` | MySQL host, e.g. `localhost` |
| `HBNB_MYSQL_DB` | `DBStorage` | Database name, e.g. `<database>` |
| `HBNB_ENV` | `DBStorage` | When set to `test`, all tables are dropped on reload |

## Run it locally

Requires Python 3, plus SQLAlchemy and a MySQL driver for database storage, Flask for `web_flask/`, and Fabric 1.x for the deployment scripts.

```bash
# File storage
./console.py
echo "all" | ./console.py

# Database storage
cat setup_mysql_dev.sql | mysql -u root -p
HBNB_TYPE_STORAGE=db HBNB_MYSQL_USER=<user> HBNB_MYSQL_PWD=<password> \
HBNB_MYSQL_HOST=localhost HBNB_MYSQL_DB=<database> ./console.py

# Tests
python3 -m unittest discover tests

# Flask app (listens on 0.0.0.0:5000)
python3 -m web_flask.7-states_list
```

Routes served by the Flask apps:

| Module | Routes |
|--------|--------|
| `0-hello_route.py` | `/` |
| `1-hbnb_route.py` | `/`, `/hbnb` |
| `2-c_route.py` | adds `/c/<text>` |
| `3-python_route.py` | adds `/python`, `/python/<text>` |
| `4-number_route.py` | adds `/number/<n>` |
| `5-number_template.py` | adds `/number_template/<n>` |
| `6-number_odd_or_even.py` | adds `/number_odd_or_even/<n>` |
| `7-states_list.py` | `/states_list` |
| `8-cities_by_states.py` | `/cities_by_states` |
| `9-states.py` | `/states`, `/states/<id>` |
| `10-hbnb_filters.py` | `/hbnb_filters` (port 5000) |
| `100-hbnb.py` | `/hbnb` |

The Fabric scripts contain the target server addresses in their `env.hosts` lists; edit them for your own servers, then run for example `fab -f 3-deploy_web_static.py deploy`.

## Authors

- Tewodros Atirsaw Awedew
- Fasil Solomon
- Bereket Zelalem
