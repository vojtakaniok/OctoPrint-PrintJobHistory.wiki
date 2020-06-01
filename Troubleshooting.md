# Installation
## Pillow

If you receive the following message during installation:
```
The headers or library files could not be found for jpeg,
a required dependency when compiling Pillow from source.
Please see the install instructions at:
https://pillow.readthedocs.io/en/latest/installation.html
```
Try this command:
```
apt install zlib1g-dev libjpeg8-dev
```
See [Issue 40](https://github.com/OllisGit/OctoPrint-PrintJobHistory/issues/40) for more details.

## SQLite3
... TODO