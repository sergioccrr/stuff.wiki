#### Basic tools

`$ brew install nmap watch wget`


#### Packages

**jq** - Command line JSON processor.

http://stedolan.github.io/jq/

`$ brew install jq`


***


**HTTPie** - Command line HTTP client, user-friendly cURL replacement.

https://github.com/jakubroztocil/httpie

`$ brew install httpie`


***


**Node.js**

https://nodejs.org/

`$ brew install node`


#### PHP 7 (with support for PostgreSQL)
```sh
$ brew tap homebrew/dupes
$ brew tap homebrew/versions
$ brew tap homebrew/homebrew-php
# brew unlink php56
$ brew install php70 --with-postgresql

# checking if the location of ZLIB install directory is defined... no
$ xcode-select --install
```