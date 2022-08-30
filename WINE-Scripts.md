# WINE Scripts

```bash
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

```