# apk to test
* https://github.com/latenssi/csawctf13/blob/master/herpderperp/herpderper.apk

# ubuntu 16 LTS
* need python-magic from apt, not from pip (for androguard)

```
ulimit -c unlimited # enable core dump
~/binaryninja/binaryninja --debug --stderr-log

# if you have core dump
gdb ~/binaryninja/binaryninja core
```