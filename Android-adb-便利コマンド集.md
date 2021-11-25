
```
adb shell "su 0 setprop persist.sys.locale ja; su 0 stop; sleep 5; su 0 start;"
```

```
adb shell pm clear $PACKAGE
```