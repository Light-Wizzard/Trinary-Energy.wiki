# Wine

Window Integration and Not Emulation.

I will put this into a script file to run, 
below is an explanation of what you will find in that file.

```bash
    # 1.
    # I could not get win10, it needs beyound wmp11 so I am using winxp, win7 still doese not get called for every package
    # Win32
    if [ -d ~/win32 ]; then rm -rf ~/win32; fi
    mkdir -p ~/win32;
    export WINEARCH=win32
    export WINEPREFIX=~/win32
    env WINEPREFIX=~/win32 wineboot -u
    # install winxp x32
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended arch=32 winxp;
    # install x64 version of winxp
    WINEPREFIX=~/win32 winetricks --unattended winxp;
    # Kill Wine Server
    WINEPREFIX=~/win32 wineboot -k -s

    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended msaa 
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended msacm32 
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended msasn1 
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended msctf 
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended msdelta 
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended msdxmocx 
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended msflxgrd 
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended msftedit 
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended mshflxgd 
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended msls31 
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended msmask 
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended mspatcha
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended msscript
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended msvcirt
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended msvcrt40
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended msxml3
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended msxml4
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended msxml6
    # Not sure which one to install
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended mfc40 
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended mfc42 
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended mfc70 
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended mfc71 
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended mfc80 
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended mfc90 
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended mfc120
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended mfc140

    wineserver -k -s; wineserver -k; WINEARCH=win32 WINEPREFIX=~/win32 wineboot -u; wine winecfg -v winxp;
    
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended -q dotnet472; # does not work in wine fully: fails dotnet48; installs all previous versoins it can

    # HERE
    
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended wsh57 
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended gdiplus
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dxvk # setup_dxvk

    # only install one if needed
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dxsdk_aug2006 
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dxsdk_jun2010 
    # setup_vkd3d_proton
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended d3drm 
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended d3dx11_43
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended d3dxof 

    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dbghelp
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended devenum
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dinput8
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dirac
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended directmusic
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended directplay
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended directshow 
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dmband
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dmcompos
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dmime
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dmloader 
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dmscript 
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dmstyle 
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dmsynth 
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dmusic32 
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dmusic
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dxdiagn 
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dxtrans 
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended hid 
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended iertutil 
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended mf 
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended ole32 
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended python27 
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended mdx
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended sdl
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended secur32
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended setupapi
    # conflicts with speechsdk and older WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended speechsdk
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended sapi

    # ? WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended wmi # win98

    # install crypt32 and wininet 
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended crypt32 wininet
    # register them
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
    WINEPREFIX=~/win32 wineboot -k
    WINEPREFIX=~/win32 wineboot -u
    #
    # Wine mscms.dll missing
    #
    # 2.
    # wine winecfg -v winxp
    #
    wineserver -k -s; wineserver -k; WINEARCH=win32 WINEPREFIX=~/win32 wineboot -u; wine winecfg -v winxp;

    # vkd3d
    WINEARCH=win32 WINEPREFIX=~/win32 setup_vkd3d_proton install
    #  dxvk
    WINEARCH=win32 WINEPREFIX=~/win32 setup_dxvk install 

    #
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended allfonts 
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended wmp9
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended wmp10
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended wmp11
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended allcodecs 
    # in allcodecs WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended icodecs 
    # failes WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended windowscodecs 
    # ? WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended cmd 

    

    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended quicktime76
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended riched30
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended richtx32
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended 
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended 
    
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks  
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks dotnetcore2 dotnetcore3 dotnetcoredesktop3 dotnet_verifier dotnet20 dotnet20sp1 dotnet20sp2 dotnet30 dotnet30sp1 dotnet35 dotnet35sp1 dotnet40 dotnet40_kb2468871 dotnet45 dotnet452 dotnet46 dotnet461 dotnet462 dotnet471 dotnet472 dotnet48
    
    # Make a folder to store your list in
    mkdir -p ~/Downloads/Wine
    # Winetricks list
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks dlls list > ~/Downloads/Wine/wine-dll-list-disc.txt
    cat ~/Downloads/Wine/wine-dll-list-disc.txt
    # Remove the description
    cut -f1 -d' ' ~/Downloads/Wine/wine-dll-list-disc.txt > ~/Downloads/Wine/wine-dll-list.sh
    cat ~/Downloads/Wine/wine-dll-list.sh
    # Remove all dlls we do not want to install
    #
    # Do not install these fills: vcrun* comctl32ocx comctl32
    sed -i 's/cabinet//g' ~/Downloads/Wine/wine-dll-list.sh
    sed -i 's/comctl32ocx//g' ~/Downloads/Wine/wine-dll-list.sh
    sed -i 's/comctl32//g' ~/Downloads/Wine/wine-dll-list.sh
    sed -i 's/directx9//g' ~/Downloads/Wine/wine-dll-list.sh
    sed -i 's/dxdiagn//g' ~/Downloads/Wine/wine-dll-list.sh
    sed -i 's/faudio1901//g' ~/Downloads/Wine/wine-dll-list.sh
    sed -i 's/faudio1902//g' ~/Downloads/Wine/wine-dll-list.sh
    sed -i 's/faudio1903//g' ~/Downloads/Wine/wine-dll-list.sh
    sed -i 's/faudio1904//g' ~/Downloads/Wine/wine-dll-list.sh
    sed -i 's/faudio1905//g' ~/Downloads/Wine/wine-dll-list.sh
    sed -i 's/faudio1906//g' ~/Downloads/Wine/wine-dll-list.sh
    sed -i 's/faudio//g' ~/Downloads/Wine/wine-dll-list.sh
    # AMD and Intel cards
    sed -i 's/galliumnine02//g' ~/Downloads/Wine/wine-dll-list.sh
    sed -i 's/galliumnine03//g' ~/Downloads/Wine/wine-dll-list.sh
    sed -i 's/galliumnine04//g' ~/Downloads/Wine/wine-dll-list.sh
    sed -i 's/galliumnine05//g' ~/Downloads/Wine/wine-dll-list.sh
    sed -i 's/galliumnine06//g' ~/Downloads/Wine/wine-dll-list.sh
    sed -i 's/galliumnine07//g' ~/Downloads/Wine/wine-dll-list.sh
    # if you do not have an AMD or Intel card uncomment these two
    # sed -i 's/galliumnine08//g' ~/Downloads/Wine/wine-dll-list.sh
    # sed -i 's/galliumnine//g' ~/Downloads/Wine/wine-dll-list.sh
    #
    sed -i 's/ie6//g' ~/Downloads/Wine/wine-dll-list.sh
    sed -i 's/ie7//g' ~/Downloads/Wine/wine-dll-list.sh
    sed -i 's/ie8//g' ~/Downloads/Wine/wine-dll-list.sh
    sed -i 's/mdac27//g' ~/Downloads/Wine/wine-dll-list.sh
    sed -i 's/mdac28//g' ~/Downloads/Wine/wine-dll-list.sh
    sed -i 's/physx//g' ~/Downloads/Wine/wine-dll-list.sh # Nvidia card required for Cuda
    sed -i 's/wmp10//g' ~/Downloads/Wine/wine-dll-list.sh
    sed -i 's/wmp9//g' ~/Downloads/Wine/wine-dll-list.sh
    sed -i 's/wmv9vcm//g' ~/Downloads/Wine/wine-dll-list.sh
    sed -i 's/xact_x64//g' ~/Downloads/Wine/wine-dll-list.sh # 64-bit only
    sed -i 's/wininet_win2k//g' ~/Downloads/Wine/wine-dll-list.sh
    sed -i 's/vcrun2003//g' ~/Downloads/Wine/wine-dll-list.sh
    sed -i 's/vcrun2005//g' ~/Downloads/Wine/wine-dll-list.sh
    sed -i 's/vcrun2008//g' ~/Downloads/Wine/wine-dll-list.sh
    sed -i 's/vcrun2010//g' ~/Downloads/Wine/wine-dll-list.sh
    sed -i 's/vcrun2012//g' ~/Downloads/Wine/wine-dll-list.sh
    sed -i 's/vcrun2013//g' ~/Downloads/Wine/wine-dll-list.sh
    sed -i 's/vcrun2015//g' ~/Downloads/Wine/wine-dll-list.sh
    sed -i 's/vcrun2017//g' ~/Downloads/Wine/wine-dll-list.sh
    sed -i 's/vcrun2019//g' ~/Downloads/Wine/wine-dll-list.sh
    sed -i 's/vcrun6sp6//g' ~/Downloads/Wine/wine-dll-list.sh
    sed -i 's/vcrun6//g' ~/Downloads/Wine/wine-dll-list.sh
    sed -i 's/jet40//g' ~/Downloads/Wine/wine-dll-list.sh
    sed -i 's/speechsdk//g' ~/Downloads/Wine/wine-dll-list.sh # conflicts with sapi
#    sed -i 's/xXx//g' ~/Downloads/Wine/wine-dll-list.sh
#    sed -i 's/xXx//g' ~/Downloads/Wine/wine-dll-list.sh
#    sed -i 's/xXx//g' ~/Downloads/Wine/wine-dll-list.sh
#    sed -i 's/xXx//g' ~/Downloads/Wine/wine-dll-list.sh
#    sed -i 's/xXx//g' ~/Downloads/Wine/wine-dll-list.sh
#    sed -i 's/xXx//g' ~/Downloads/Wine/wine-dll-list.sh

    # Remove blank lines
    sed -i '/^$/d' ~/Downloads/Wine/wine-dll-list.sh
    #
    mkdir -p ~/Downloads/Wine/wine-dll-list-bash.sh
    truncate -s 0 ~/Downloads/Wine/wine-dll-list-bash.sh 
    sed 's|^|WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended |' ~/Downloads/Wine/wine-dll-list.sh >> ~/Downloads/Wine/wine-dll-list-bash.sh
    cat ~/Downloads/Wine/wine-dll-list-bash.sh
    # ~/Downloads/Wine/wine-dll-list-bash.sh
    # 
    # 3.
    #
    # USB -> kobo
    # 
    # XP or newer -> safari art2k7min
    #
    # hangs -> mdac28 jet40

    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks 
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks kindle 
    #

```