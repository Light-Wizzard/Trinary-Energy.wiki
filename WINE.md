# WINE

Window Integration and Not Emulation.

I will put this into a script file to run, 
below is an explanation of what you will find in that file.

```bash
    # register crypt32 and wininet 
cat >/tmp/browser$$.reg <<EOF
Windows Registry Editor Version 5.00

[HKEY_CURRENT_USER\Software\Wine\DllOverrides]
"*crypt32"="builtin,native"
"*wininet"="builtin,native"
EOF
    wine regedit /tmp/browser$$.reg
    rm -f /tmp/browser$$.reg 
    #
    # Reboot Windows
    WINEPREFIX=~/win32 wineserver -k -s; WINEPREFIX=~/win32 wineserver -k; WINEARCH=win32 WINEPREFIX=~/win32 wineboot -u; WINEPREFIX=~/win32 wine winecfg -v winxp;
```