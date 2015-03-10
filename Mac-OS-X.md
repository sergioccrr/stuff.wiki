#### Cambiar la ubicación donde se guardan las capturas de pantalla

```
$ mkdir ~/Pictures/Screenshots

$ defaults write com.apple.screencapture location ~/Pictures/Screenshots

$ killall SystemUIServer
```


#### Disable the character accent menu
```
$ defaults write -g ApplePressAndHoldEnabled -bool false
```
