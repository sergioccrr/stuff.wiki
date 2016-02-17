#### Packages

* Sass - https://github.com/nathos/sass-textmate-bundle
* JsFormat - https://github.com/jdc0589/JsFormat
* HTML Mustache - https://github.com/adamchainz/SublimeHTMLMustache
* sublime-react - https://github.com/reactjs/sublime-react
* ApacheConf - https://github.com/colinta/ApacheConf.tmLanguage


#### Preferences

```json
{
    "default_line_ending": "unix",
    "rulers": [80, 120],
    "trim_trailing_white_space_on_save": true
}
```

**Preferences -> Key Bindings - User**
```json
[
	{ "keys": ["ctrl+ç"], "command": "toggle_comment", "args": { "block": false } },
	{ "keys": ["ctrl+shift+ç"], "command": "toggle_comment", "args": { "block": true } }
]
```

#### Mac OS X Command Line
```
ln -s "/Applications/Sublime Text 2.app/Contents/SharedSupport/bin/subl" /usr/local/bin
```


#### Associate extension with syntax
```
View -> Syntax -> Open all with current extension as...
```
