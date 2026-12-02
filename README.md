# Torinoko

## Lightweight encrypted note sharing tool

Create an ecrypted note with a unique URL to share with someone else. 

Each note has an expiration date, and an optional passphrase. All notes are enrypted in the database. If you use a passphrase it will not be possible to read the note without knowing that passphrase, even with direct access to the database.

This project takes most of it's inspiration from [Onetimesecret](https://onetimesecret.com).


## Basic Requirements

* [uv](https://docs.astral.sh/uv/)
* [Python 3.11+](https://www.python.org) (uv will install it if needed)
* [Sqlite 3](https://sqlite.org)


## Quick install

* Clone this repository.
* `cd` into it.
* Install dependencies `uv sync`.
* Create config.py. Use config-sample.py as a guide.
* Run the project in debug mode with `uv run flask --debug run`.
* Check types with `uv run ty check`. `uv sync` installs [ty](https://docs.astral.sh/ty/) as a development tool.


## Deploying

See [deploy/README.md](deploy/README.md) for example nginx and systemd files, why rate limiting and security headers live in nginx, and how to check usage stats.
