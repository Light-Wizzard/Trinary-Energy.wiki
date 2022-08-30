# WINE

Window Integration and Not Emulation.

I will put this into a script file to run, 
below is an explanation of what you will find in that file.

```bash
    if [ -d ~/win32 ]; then rm -rf ~/win32; fi
    mkdir -p ~/win32;
    export WINEARCH=win32
    export WINEPREFIX=~/win32
    # env WINEPREFIX=~/win32 wineboot -u
    # install winxp x32
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended arch=32 winxp;
    # install x64 version of winxp
    WINEPREFIX=~/win32 winetricks --unattended winxp;
    # Kill Wine Server
    WINEPREFIX=~/win32 wineboot -k -s
    # MS
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended msaa      # MS Active Accessibility (oleacc.dll, oleaccrc.dll, msaatext.dll) (Microsoft, 2003) [downloadable,cached]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended msacm32   # MS ACM32 (Microsoft, 2003) [downloadable,cached]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended msasn1    # MS ASN1 (Microsoft, 2003) [downloadable,cached]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended msctf     # MS Text Service Module (Microsoft, 2003) [downloadable,cached]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended msdelta   # MSDelta differential compression library (Microsoft, 2011) [downloadable,cached]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended msdxmocx  # MS Windows Media Player 2 ActiveX control for VB6 (Microsoft, 1999) [downloadable,cached]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended msflxgrd  # MS FlexGrid Control (msflxgrd.ocx) (Microsoft, 2012) [downloadable,cached]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended msftedit  # Microsoft RichEdit Control (Microsoft, 2011) [downloadable,cached]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended mshflxgd  # MS Hierarchical FlexGrid Control (mshflxgd.ocx) (Microsoft, 2012) [downloadable,cached]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended msls31    # MS Line Services (Microsoft, 2001) [downloadable,cached]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended msmask    # MS Masked Edit Control (Microsoft, 2009) [downloadable,cached]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended mspatcha  # MS mspatcha (Microsoft, 2004) [downloadable,cached]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended msscript  # MS Windows Script Control (Microsoft, 2004) [downloadable,cached]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended msvcirt   # Visual C++ 6 SP4 msvcirt library; part of vcrun6 (Microsoft, 2000) [downloadable,cached]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended msvcrt40  # fixme (Microsoft, 2011) [downloadable,cached]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended msxml3    # MS XML Core Services 3.0 (Microsoft, 2005) [downloadable]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended msxml4    # MS XML Core Services 4.0 (Microsoft, 2009) [downloadable]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended msxml6    # MS XML Core Services 6.0 sp2 (Microsoft, 2009) [downloadable,cached]
    # MFC
    # Not sure which one to install
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended mfc40     # MS mfc40 (Microsoft Foundation Classes from win7sp1) (Microsoft, 1999) [downloadable,cached]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended mfc42     # Visual C++ 6 SP4 mfc42 library; part of vcrun6 (Microsoft, 2000) [downloadable,cached]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended mfc70     # Visual Studio (.NET) 2002 mfc70 library (Microsoft, 2006) [downloadable]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended mfc71     # Visual C++ 2003 mfc71 library; part of vcrun2003 (Microsoft, 2003) [downloadable]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended mfc80     # Visual C++ 2005 mfc80 library; part of vcrun2005 (Microsoft, 2011) [downloadable]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended mfc80     # Visual C++ 2005 mfc80 library; part of vcrun2005 (Microsoft, 2011) [downloadable]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended mfc90     # Visual C++ 2008 mfc90 library; part of vcrun2008 (Microsoft, 2011) [downloadable,cached]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended mfc100    # Visual C++ 2010 mfc100 library; part of vcrun2010 (Microsoft, 2010) [downloadable]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended mfc110    # Visual C++ 2012 mfc110 library; part of vcrun2012 (Microsoft, 2012) [downloadable]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended mfc120    # Visual C++ 2013 mfc120 library; part of vcrun2013 (Microsoft, 2013) [downloadable]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended mfc140    # Visual C++ 2015 mfc140 library; part of vcrun2015 (Microsoft, 2015) [downloadable,cached]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended mf        # MS Media Foundation (Microsoft, 2011) [downloadable,cached]
    # Dot Net
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dotnet11sp1 # MS .NET 1.1 SP1 (Microsoft, 2004) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dotnet11    # MS .NET 1.1 (Microsoft, 2003) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dotnet20sp1 # MS .NET 2.0 SP1 (Microsoft, 2008) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dotnet20sp2 # MS .NET 2.0 SP2 (Microsoft, 2009) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dotnet20    # MS .NET 2.0 (Microsoft, 2006) [downloadable,cached]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dotnet30sp1 # MS .NET 3.0 SP1 (Microsoft, 2007) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dotnet30    # MS .NET 3.0 (Microsoft, 2006) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dotnet35sp1 # MS .NET 3.5 SP1 (Microsoft, 2008) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dotnet35    # MS .NET 3.5 (Microsoft, 2007) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dotnet40_kb2468871 # MS .NET 4.0 KB2468871 (Microsoft, 2011) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dotnet40    # MS .NET 4.0 (Microsoft, 2011) [downloadable,cached]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dotnet452   # MS .NET 4.5.2 (Microsoft, 2012) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dotnet45    # MS .NET 4.5 (Microsoft, 2012) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dotnet461   # MS .NET 4.6.1 (Microsoft, 2015) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dotnet462   # MS .NET 4.6.2 (Microsoft, 2016) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dotnet46    # MS .NET 4.6 (Microsoft, 2015) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dotnet471   # MS .NET 4.7.1 (Microsoft, 2017) [downloadable]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dotnet472     # MS .NET 4.7.2 (Microsoft, 2018) [downloadable] does not work in wine fully: fails dotnet48; installs all previous versoins it can
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dotnet48    # MS .NET 4.8 (Microsoft, 2019) [downloadable,cached]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dotnetcore2 # MS .NET Core Runtime 2.1 LTS (Microsoft, 2020) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dotnetcore3 # MS .NET Core Runtime 3.1 LTS (Microsoft, 2020) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dotnetcoredesktop3  # MS .NET Core Desktop Runtime 3.1 LTS (Microsoft, 2020) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dotnet_verifier     # MS .NET Verifier (Microsoft, 2016) [downloadable]
    # Required
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended wsh57         # MS Windows Script Host 5.7 (Microsoft, 2007) [downloadable,cached]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended gdiplus       # MS GDI+ (Microsoft, 2011) [downloadable,cached]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended gdiplus_winxp # MS GDI+ (Microsoft, 2009) [cached]
    # Direct X
    # setup_vkd3d_proton
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dxvk0054 # Vulkan-based D3D11 implementation for Linux / Wine (0.54) (Philip Rebohle, 2017) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dxvk0060 # Vulkan-based D3D11 implementation for Linux / Wine (0.60) (Philip Rebohle, 2017) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dxvk0061 # Vulkan-based D3D11 implementation for Linux / Wine (0.61) (Philip Rebohle, 2017) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dxvk0062 # Vulkan-based D3D11 implementation for Linux / Wine (0.62) (Philip Rebohle, 2017) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dxvk0063 # Vulkan-based D3D11 implementation for Linux / Wine (0.63) (Philip Rebohle, 2017) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dxvk0064 # Vulkan-based D3D11 implementation for Linux / Wine (0.64) (Philip Rebohle, 2017) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dxvk0065 # Vulkan-based D3D11 implementation for Linux / Wine (0.65) (Philip Rebohle, 2017) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dxvk0070 # Vulkan-based D3D10/D3D11 implementation for Linux / Wine (0.70) (Philip Rebohle, 2017) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dxvk0071 # Vulkan-based D3D10/D3D11 implementation for Linux / Wine (0.71) (Philip Rebohle, 2017) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dxvk0072 # Vulkan-based D3D10/D3D11 implementation for Linux / Wine (0.72) (Philip Rebohle, 2017) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dxvk0080 # Vulkan-based D3D10/D3D11 implementation for Linux / Wine (0.80) (Philip Rebohle, 2017) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dxvk0081 # Vulkan-based D3D10/D3D11 implementation for Linux / Wine (0.81) (Philip Rebohle, 2017) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dxvk0090 # Vulkan-based D3D10/D3D11 implementation for Linux / Wine (0.90) (Philip Rebohle, 2017) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dxvk0091 # Vulkan-based D3D10/D3D11 implementation for Linux / Wine (0.91) (Philip Rebohle, 2017) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dxvk0092 # Vulkan-based D3D10/D3D11 implementation for Linux / Wine (0.92) (Philip Rebohle, 2017) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dxvk0093 # Vulkan-based D3D10/D3D11 implementation for Linux / Wine (0.93) (Philip Rebohle, 2017) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dxvk0094 # Vulkan-based D3D10/D3D11 implementation for Linux / Wine (0.94) (Philip Rebohle, 2017) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dxvk0095 # Vulkan-based D3D10/D3D11 implementation for Linux / Wine (0.95) (Philip Rebohle, 2017) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dxvk0096 # Vulkan-based D3D10/D3D11 implementation for Linux / Wine (0.96) (Philip Rebohle, 2017) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dxvk1000 # Vulkan-based D3D10/D3D11 implementation for Linux / Wine (1.0) (Philip Rebohle, 2017) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dxvk1001 # Vulkan-based D3D10/D3D11 implementation for Linux / Wine (1.0.1) (Philip Rebohle, 2017) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dxvk1002 # Vulkan-based D3D10/D3D11 implementation for Linux / Wine (1.0.2) (Philip Rebohle, 2017) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dxvk1003 # Vulkan-based D3D10/D3D11 implementation for Linux / Wine (1.0.3) (Philip Rebohle, 2017) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dxvk1011 # Vulkan-based D3D10/D3D11 implementation for Linux / Wine (1.1.1) (Philip Rebohle, 2017) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dxvk1020 # Vulkan-based D3D10/D3D11 implementation for Linux / Wine (1.2) (Philip Rebohle, 2017) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dxvk1021 # Vulkan-based D3D10/D3D11 implementation for Linux / Wine (1.2.1) (Philip Rebohle, 2017) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dxvk1022 # Vulkan-based D3D10/D3D11 implementation for Linux / Wine (1.2.2) (Philip Rebohle, 2017) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dxvk1023 # Vulkan-based D3D10/D3D11 implementation for Linux / Wine (1.2.3) (Philip Rebohle, 2017) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dxvk1030 # Vulkan-based D3D10/D3D11 implementation for Linux / Wine (1.3) (Philip Rebohle, 2017) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dxvk1031 # Vulkan-based D3D10/D3D11 implementation for Linux / Wine (1.3.1) (Philip Rebohle, 2017) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dxvk1032 # Vulkan-based D3D10/D3D11 implementation for Linux / Wine (1.3.2) (Philip Rebohle, 2017) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dxvk1033 # Vulkan-based D3D10/D3D11 implementation for Linux / Wine (1.3.3) (Philip Rebohle, 2017) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dxvk1034 # Vulkan-based D3D10/D3D11 implementation for Linux / Wine (1.3.4) (Philip Rebohle, 2017) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dxvk1040 # Vulkan-based D3D10/D3D11 implementation for Linux / Wine (1.4) (Philip Rebohle, 2017) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dxvk1041 # Vulkan-based D3D10/D3D11 implementation for Linux / Wine (1.4.1) (Philip Rebohle, 2017) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dxvk1042 # Vulkan-based D3D10/D3D11 implementation for Linux / Wine (1.4.2) (Philip Rebohle, 2017) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dxvk1043 # Vulkan-based D3D10/D3D11 implementation for Linux / Wine (1.4.3) (Philip Rebohle, 2017) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dxvk1044 # Vulkan-based D3D10/D3D11 implementation for Linux / Wine (1.4.4) (Philip Rebohle, 2017) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dxvk1045 # Vulkan-based D3D10/D3D11 implementation for Linux / Wine (1.4.5) (Philip Rebohle, 2017) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dxvk1046 # Vulkan-based D3D10/D3D11 implementation for Linux / Wine (1.4.6) (Philip Rebohle, 2017) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dxvk1050 # Vulkan-based D3D9/D3D10/D3D11 implementation for Linux / Wine (1.5) (Philip Rebohle, 2017) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dxvk1051 # Vulkan-based D3D9/D3D10/D3D11 implementation for Linux / Wine (1.5.1) (Philip Rebohle, 2017) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dxvk1052 # Vulkan-based D3D9/D3D10/D3D11 implementation for Linux / Wine (1.5.2) (Philip Rebohle, 2017) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dxvk1053 # Vulkan-based D3D9/D3D10/D3D11 implementation for Linux / Wine (1.5.3) (Philip Rebohle, 2017) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dxvk1054 # Vulkan-based D3D9/D3D10/D3D11 implementation for Linux / Wine (1.5.4) (Philip Rebohle, 2017) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dxvk1055 # Vulkan-based D3D9/D3D10/D3D11 implementation for Linux / Wine (1.5.5) (Philip Rebohle, 2017) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dxvk1060 # Vulkan-based D3D9/D3D10/D3D11 implementation for Linux / Wine (1.6) (Philip Rebohle, 2017) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dxvk1061 # Vulkan-based D3D9/D3D10/D3D11 implementation for Linux / Wine (1.6.1) (Philip Rebohle, 2017) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dxvk1070 # Vulkan-based D3D9/D3D10/D3D11 implementation for Linux / Wine (1.7) (Philip Rebohle, 2017) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dxvk1071 # Vulkan-based D3D9/D3D10/D3D11 implementation for Linux / Wine (1.7.1) (Philip Rebohle, 2017) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dxvk1072 # Vulkan-based D3D9/D3D10/D3D11 implementation for Linux / Wine (1.7.2) (Philip Rebohle, 2017) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dxvk1073 # Vulkan-based D3D9/D3D10/D3D11 implementation for Linux / Wine (1.7.3) (Philip Rebohle, 2017) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dxvk1080 # Vulkan-based D3D9/D3D10/D3D11 implementation for Linux / Wine (1.8) (Philip Rebohle, 2017) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dxvk1081 # Vulkan-based D3D9/D3D10/D3D11 implementation for Linux / Wine (1.8.1) (Philip Rebohle, 2017) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dxvk1090 # Vulkan-based D3D9/D3D10/D3D11 implementation for Linux / Wine (1.9) (Philip Rebohle, 2017) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dxvk1091 # Vulkan-based D3D9/D3D10/D3D11 implementation for Linux / Wine (1.9.1) (Philip Rebohle, 2017) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dxvk1092 # Vulkan-based D3D9/D3D10/D3D11 implementation for Linux / Wine (1.9.2) (Philip Rebohle, 2017) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dxvk1093 # Vulkan-based D3D9/D3D10/D3D11 implementation for Linux / Wine (1.9.3) (Philip Rebohle, 2017) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dxvk1094 # Vulkan-based D3D9/D3D10/D3D11 implementation for Linux / Wine (1.9.4) (Philip Rebohle, 2017) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dxvk1100 # Vulkan-based D3D9/D3D10/D3D11 implementation for Linux / Wine (1.10) (Philip Rebohle, 2017) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dxvk1101 # Vulkan-based D3D9/D3D10/D3D11 implementation for Linux / Wine (1.10.1) (Philip Rebohle, 2017) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dxvk1102 # Vulkan-based D3D9/D3D10/D3D11 implementation for Linux / Wine (1.10.2) (Philip Rebohle, 2017) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dxvk1103 # Vulkan-based D3D9/D3D10/D3D11 implementation for Linux / Wine (1.10.3) (Philip Rebohle, 2017) [downloadable]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dxvk       # Vulkan-based D3D9/D3D10/D3D11 implementation for Linux / Wine (latest) (Philip Rebohle, 2017) [downloadable]  setup_dxvk
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended vkd3d      # Vulkan-based D3D12 implementation for Linux / Wine (latest) (Hans-Kristian Arntzen , 2020) [downloadable]
    # Direct X SDK
    # only install one if needed
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dxsdk_aug2006 
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dxsdk_jun2010 
    # Direct X Complirer
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended d3dcompiler_42 # MS d3dcompiler_42.dll (Microsoft, 2010) [downloadable,cached]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended d3dcompiler_43 # MS d3dcompiler_43.dll (Microsoft, 2010) [downloadable,cached]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended d3dcompiler_46 # MS d3dcompiler_46.dll (Microsoft, 2010) [downloadable,cached]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended d3dcompiler_47 # MS d3dcompiler_47.dll (Microsoft, FIXME) [downloadable,cached]
    # Direct X 
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended d3drm            # MS d3drm.dll (Microsoft, 2010) [downloadable,cached]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended d3dx10_43      # MS d3dx10_43.dll (Microsoft, 2010) [downloadable,cached]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended d3dx10         # MS d3dx10_??.dll from DirectX user redistributable (Microsoft, 2010) [downloadable,cached]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended d3dx11_42 # MS d3dx11_42.dll (Microsoft, 2010) [downloadable,cached]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended d3dx11_43  # MS d3dx11_43.dll (Microsoft, 2010) [downloadable,cached]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended d3dx9_24 # MS d3dx9_24.dll (Microsoft, 2010) [downloadable,cached]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended d3dx9_25 # MS d3dx9_25.dll (Microsoft, 2010) [downloadable,cached]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended d3dx9_26 # MS d3dx9_26.dll (Microsoft, 2010) [downloadable,cached]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended d3dx9_27 # MS d3dx9_27.dll (Microsoft, 2010) [downloadable,cached]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended d3dx9_28 # MS d3dx9_28.dll (Microsoft, 2010) [downloadable,cached]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended d3dx9_29 # MS d3dx9_29.dll (Microsoft, 2010) [downloadable,cached]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended d3dx9_30 # MS d3dx9_30.dll (Microsoft, 2010) [downloadable,cached]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended d3dx9_31 # MS d3dx9_31.dll (Microsoft, 2010) [downloadable,cached]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended d3dx9_32 # MS d3dx9_32.dll (Microsoft, 2010) [downloadable,cached]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended d3dx9_33 # MS d3dx9_33.dll (Microsoft, 2010) [downloadable,cached]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended d3dx9_34 # MS d3dx9_34.dll (Microsoft, 2010) [downloadable,cached]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended d3dx9_35 # MS d3dx9_35.dll (Microsoft, 2010) [downloadable,cached]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended d3dx9_36 # MS d3dx9_36.dll (Microsoft, 2010) [downloadable,cached]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended d3dx9_37 # MS d3dx9_37.dll (Microsoft, 2010) [downloadable,cached]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended d3dx9_38 # MS d3dx9_38.dll (Microsoft, 2010) [downloadable,cached]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended d3dx9_39 # MS d3dx9_39.dll (Microsoft, 2010) [downloadable,cached]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended d3dx9_40 # MS d3dx9_40.dll (Microsoft, 2010) [downloadable,cached]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended d3dx9_41 # MS d3dx9_41.dll (Microsoft, 2010) [downloadable,cached]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended d3dx9_42 # MS d3dx9_42.dll (Microsoft, 2010) [downloadable,cached]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended d3dx9_43 # MS d3dx9_43.dll (Microsoft, 2010) [downloadable,cached]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended d3dx9    # MS d3dx9_??.dll from DirectX 9 redistributable (Microsoft, 2010) [downloadable,cached]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended d3dxof     # MS d3dxof.dll from DirectX user redistributable (Microsoft, 2010) [downloadable,cached]
    # Direct X Diagnostics
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dx8vb # MS dx8vb.dll from DirectX 8.1 runtime (Microsoft, 2001) [downloadable]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dxdiagn_feb2010 # DirectX Diagnostic Library (February 2010) (Microsoft, 2010) [downloadable,cached]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dxdiagn # DirectX Diagnostic Library (Microsoft, 2011) [downloadable,cached]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dxdiag  # DirectX Diagnostic Tool (Microsoft, 2010) [downloadable,cached]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dxtrans # MS dxtrans.dll (Microsoft, 2002) [downloadable,cached]
    # Help
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dbghelp # MS dbghelp (Microsoft, 2008) [downloadable,cached]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended devenum # MS devenum.dll from DirectX user redistributable (Microsoft, 2010) [downloadable,cached]
    # Direct Input
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dinput8  # MS DirectInput 8 from DirectX user redistributable (Microsoft, 2010) [downloadable,cached]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dinput # MS dinput.dll; breaks mouse, use only on Rayman 2 etc. (Microsoft, 2010) [downloadable,cached]
    # Direct X 
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended mdx           #  Managed DirectX (Microsoft, 2006) [downloadable,cached]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dirac         # The Dirac directshow filter v1.0.2 (Dirac, 2009) [downloadable,cached]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended directmusic   # MS DirectMusic from DirectX user redistributable (Microsoft, 2010) [downloadable,cached]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended directplay    # MS DirectPlay from DirectX user redistributable (Microsoft, 2010) [downloadable,cached]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended directshow    # DirectShow runtime DLLs (amstream, qasf, qcap, qdvd, qedit, quartz) (Microsoft, 2011) [downloadable,cached]
    # Deprecated WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended  directx9   # MS DirectX 9 (Deprecated, no-op) (Microsoft, 2010) [downloadable]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dmband        # MS dmband.dll from DirectX user redistributable (Microsoft, 2010) [downloadable,cached]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dmcompos      # MS dmcompos.dll from DirectX user redistributable (Microsoft, 2010) [downloadable,cached]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dmime         # MS dmime.dll from DirectX user redistributable (Microsoft, 2010) [downloadable,cached]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dmloader      # MS dmloader.dll from DirectX user redistributable (Microsoft, 2010) [downloadable,cached]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dmscript      # MS dmscript.dll from DirectX user redistributable (Microsoft, 2010) [downloadable,cached]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dmstyle       # MS dmstyle.dll from DirectX user redistributable (Microsoft, 2010) [downloadable,cached]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dmsynth       # MS dmsynth.dll from DirectX user redistributable (Microsoft, 2010) [downloadable,cached]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dmusic32      # MS dmusic32.dll from DirectX user redistributable (Microsoft, 2006) [downloadable,cached]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dmusic        # MS dmusic.dll from DirectX user redistributable (Microsoft, 2010) [downloadable,cached]
    # 
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dsound  # MS DirectSound from DirectX user redistributable (Microsoft, 2010) [downloadable,cached]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dswave  # MS dswave.dll from DirectX user redistributable (Microsoft, 2010) [downloadable,cached]
    # MS Runtime
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended iertutil  # MS Runtime Utility (Microsoft, 2011) [downloadable,cached]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended hid       # MS hid (Microsoft, 2003) [downloadable,cached] 
    # MS Runtime
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended sapi      # MS Speech API (Microsoft, 2011) [downloadable,cached]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended sdl       #  Simple DirectMedia Layer (Sam Lantinga, 2012) [downloadable]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended secur32   # MS Security Support Provider Interface (Microsoft, 2011) [downloadable,cached]
    # winetricks wineboot mscms.dll is missing WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended setupapi  # MS Setup API (Microsoft, 2004) [downloadable,cached]
    # conflicts with sapi WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended shockwave # Shockwave (Adobe, 2018) [downloadable]
    # conflicts with speechsdk and older WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended speechsdk # MS Speech SDK 5.1 (Microsoft, 2009) [downloadable]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended tabctl32  # Microsoft Tabbed Dialog Control 6.0 (tabctl32.ocx) (Microsoft, 2012) [downloadable,cached]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended updspapi  # Windows Update Service API (Microsoft, 2004) [downloadable,cached]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended urlmon    # MS urlmon (Microsoft, 2011) [downloadable,cached]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended usp10     # Uniscribe (Microsoft, 2011) [downloadable,cached]
    # install crypt32 and wininet 
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended crypt32 # MS crypt32 (Microsoft, 2004) [downloadable,cached]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended wininet # MS Windows Internet API (Microsoft, 2011) [downloadable,cached]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended wininet_win2k # MS Windows Internet API (Microsoft, 2008) [downloadable,cached]
    # Reboot
    WINEPREFIX=~/win32 wineserver -k -s; WINEPREFIX=~/win32 wineserver -k; WINEARCH=win32 WINEPREFIX=~/win32 wineboot -u; WINEPREFIX=~/win32 wine winecfg -v winxp;
    # vkd3d
    WINEARCH=win32 WINEPREFIX=~/win32 setup_vkd3d_proton install
    #  dxvk
    WINEARCH=win32 WINEPREFIX=~/win32 setup_dxvk install 
    # Reboot
    WINEPREFIX=~/win32 wineserver -k -s; WINEPREFIX=~/win32 wineserver -k; WINEARCH=win32 WINEPREFIX=~/win32 wineboot -u; WINEPREFIX=~/win32 wine winecfg -v winxp;
    # Windows Media Player
    # failed WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended wmi #  Windows Management Instrumentation (aka WBEM) Core 1.5 (Microsoft, 2000) [downloadable,cached] win98
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended wmp9       # Windows Media Player 9 (Microsoft, 2003) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended wmv9vcm    # MS Windows Media Video 9 Video Compression Manager (Microsoft, 2013) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended wmp10      # Windows Media Player 10 (Microsoft, 2006) [downloadable]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended wmp11        # Windows Media Player 11 (Microsoft, 2007) [downloadable,cached]
    # Codec
    # in allcodecs WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended icodecs 
    # fails WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended windowscodecs # MS Windows Imaging Component (Microsoft, 2006) [downloadable,cached]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended allcodecs # All codecs (dirac, ffdshow, icodecs, cinepak, l3codecx, xvid) except wmp (various, 1995-2009) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended icodecs # Indeo codecs (Intel, 1998) [downloadable,cached]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended cinepak   # Cinepak Codec (Radius, 1995) [downloadable,cached]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended xvid      # Xvid Video Codec (xvid.org, 2009) [downloadable,cached]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended ffdshow   # ffdshow video codecs (doom9 folks, 2010) [downloadable,cached]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended l3codecx  # MPEG Layer-3 Audio Codec for Microsoft DirectShow (Microsoft, 2010) [downloadable,cached]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended ogg       # OpenCodecs 0.85: FLAC, Speex, Theora, Vorbis, WebM (Xiph.Org Foundation, 2011) [downloadable]
    # Reboot
    WINEPREFIX=~/win32 wineserver -k -s; WINEPREFIX=~/win32 wineserver -k; WINEARCH=win32 WINEPREFIX=~/win32 wineboot -u; WINEPREFIX=~/win32 wine winecfg -v winxp;
    # Fonts
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended allfonts 
    # 
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended webio         # MS Windows Web I/O (Microsoft, 2011) [downloadable,cached]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended winhttp       # MS Windows HTTP Services (Microsoft, 2005) [downloadable,cached]
    #
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended amstream  # MS amstream.dll (Microsoft, 2011) [downloadable,cached]
    # Access
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended art2k7min # MS Access 2007 runtime (Microsoft, 2007) [downloadable]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended art2kmin  # MS Access 2000 runtime (Microsoft, 2000) [downloadable]
    # Adobe
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended atmlib    # Adobe Type Manager (Adobe, 2009) [downloadable,cached]
    # 
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended avifil32  # MS avifil32 (Microsoft, 2004) [downloadable,cached]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended binkw32   # RAD Game Tools binkw32.dll (RAD Game Tools, Inc., 2000) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended cabinet # Microsoft cabinet.dll (Microsoft, 2002) [downloadable,cached]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended cmd     #  MS cmd.exe (Microsoft, 2004) [downloadable,cached]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended cnc_ddraw # Reimplentation of ddraw for CnC games (CnCNet, 2021) [downloadable,cached]
    # Preinstalled WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended comctl32ocx # MS comctl32.ocx and mscomctl.ocx, comctl32 wrappers for VB6 (Microsoft, 2012) [downloadable,cached]
    # Preinstalled WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended comctl32 # MS common controls 5.80 (Microsoft, 2001) [downloadable,cached]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended comdlg32ocx # Common Dialog ActiveX Control for VB6 (Microsoft, 2012) [downloadable,cached]
    #   
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dpvoice # Microsoft dpvoice dpvvox dpvacm Audio dlls (Microsoft, 2002) [downloadable,cached]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended dsdmo   # MS dsdmo.dll (Microsoft, 2010) [downloadable,cached]
    # 
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended esent # MS Extensible Storage Engine (Microsoft, 2011) [downloadable,cached]
    # faudio
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended faudio1901 # FAudio (xaudio reimplementation, with xna support) builds for win32 (19.01) (Kron4ek, 2019) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended faudio1902 # FAudio (xaudio reimplementation, with xna support) builds for win32 (19.02) (Kron4ek, 2019) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended faudio1903 # FAudio (xaudio reimplementation, with xna support) builds for win32 (19.03) (Kron4ek, 2019) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended faudio1904 # FAudio (xaudio reimplementation, with xna support) builds for win32 (19.04) (Kron4ek, 2019) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended faudio1905 # FAudio (xaudio reimplementation, with xna support) builds for win32 (19.05) (Kron4ek, 2019) [downloadable]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended faudio190607 # FAudio (xaudio reimplementation, with xna support) builds for win32 (19.06.07) (Kron4ek, 2019) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended faudio1906 # FAudio (xaudio reimplementation, with xna support) builds for win32 (19.06) (Kron4ek, 2019) [downloadable,cached]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended faudio     # FAudio (xaudio reimplementation, with xna support) builds for win32 (latest) (Kron4ek, 2019) [downloadable]
    # 
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended filever # Microsoft's filever, for dumping file version info (Microsoft, 20??) [downloadable]
    # galliumnine
    # if you do not have an AMD or Intel card uncomment these
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended galliumnine02 # Gallium Nine Standalone (v0.2) (Gallium Nine Team, 2019) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended galliumnine03 # Gallium Nine Standalone (v0.3) (Gallium Nine Team, 2019) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended galliumnine04 # Gallium Nine Standalone (v0.4) (Gallium Nine Team, 2019) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended galliumnine05 # Gallium Nine Standalone (v0.5) (Gallium Nine Team, 2019) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended galliumnine06 # Gallium Nine Standalone (v0.6) (Gallium Nine Team, 2020) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended galliumnine07 # Gallium Nine Standalone (v0.7) (Gallium Nine Team, 2020) [downloadable]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended galliumnine08   # Gallium Nine Standalone (v0.8) (Gallium Nine Team, 2021) [downloadable,cached]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended galliumnine     # Gallium Nine Standalone (latest) (Gallium Nine Team, 2019) [downloadable]
    #
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended gfw           # MS Games For Windows Live (xlive.dll) (Microsoft, 2008) [downloadable,cached]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended glidewrapper  # GlideWrapper (Rolf Neuberger, 2005) [downloadable]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended glut          # The glut utility library for OpenGL (Mark J. Kilgard, 2001) [downloadable]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended gmdls         # General MIDI DLS Collection (Microsoft / Roland, 1999) [downloadable,cached]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended hid           # MS hid (Microsoft, 2003) [downloadable,cached]
    # ie
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended ie6 #  Internet Explorer 6 (Microsoft, 2002) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended ie7 #  Internet Explorer 7 (Microsoft, 2008) [downloadable]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended ie8_kb2936068 # Cumulative Security Update for Internet Explorer 8 (Microsoft, 2014) [downloadable]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended ie8 #  Internet Explorer 8 (Microsoft, 2009) [downloadable]
    # 
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended iertutil      # MS Runtime Utility (Microsoft, 2011) [downloadable,cached]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended itircl        # MS itircl.dll (Microsoft, 1999) [downloadable,cached]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended itss          # MS itss.dll (Microsoft, 1999) [downloadable,cached]
    # Hangs WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended jet40 # MS Jet 4.0 Service Pack 8 (Microsoft, 2003) [downloadable]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended lavfilters702 # LAV Filters 0.70.2 (Hendrik Leppkes, 2017) [downloadable,cached]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended lavfilters    # LAV Filters (Hendrik Leppkes, 2019) [downloadable]
    # 
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended nuget # NuGet Package manager (Outercurve Foundation, 2013) [downloadable]
    # 
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended ole32    # MS ole32 Module (ole32.dll) (Microsoft, 2004) [downloadable,cached]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended oleaut32 # MS oleaut32.dll (Microsoft, 2011) [downloadable,cached]
    # 
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended pdh_nt4  # MS pdh.dll (Performance Data Helper); WinNT 4.0 Version (Microsoft, 1997) [downloadable]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended pdh      # MS pdh.dll (Performance Data Helper) (Microsoft, 2011) [downloadable,cached]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended peverify # MS peverify (from .NET 2.0 SDK) (Microsoft, 2006) [downloadable]
    # Nvidia card required for Cuda WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended physx # PhysX (Nvidia, 2021) [downloadable]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended pngfilt # pngfilt.dll (from winxp) (Microsoft, 2004) [downloadable,cached]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended prntvpt # prntvpt.dll (Microsoft, 2011) [downloadable,cached]
    # python
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended python26 # Python interpreter 2.6.2 (Python Software Foundaton, 2009) [downloadable]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended python27   # Python interpreter 2.7.16 (Python Software Foundaton, 2019) [downloadable]
    # 
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended qasf  # qasf.dll (Microsoft, 2011) [downloadable,cached]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended qcap  # qcap.dll (Microsoft, 2011) [downloadable,cached]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended qdvd  # qdvd.dll (Microsoft, 2011) [downloadable,cached]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended qedit # qedit.dll (Microsoft, 2011) [downloadable,cached]
    # quartz
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended quartz_feb2010 # quartz.dll (February 2010) (Microsoft, 2010) [downloadable,cached]
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended quartz       # quartz.dll (Microsoft, 2011) [downloadable,cached]
    # 
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended quicktime72 # Apple QuickTime 7.2 (Apple, 2010) [downloadable]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended quicktime76   # Apple QuickTime 7.6 (Apple, 2010) [downloadable]
    # MS RichEdit Control
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended riched20 # MS RichEdit Control 2.0 (riched20.dll) (Microsoft, 2004) [downloadable,cached]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended riched30 # MS RichEdit Control 3.0 (riched20.dll, msls31.dll) (Microsoft, 2001) [downloadable]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended richtx32 # MS Rich TextBox Control 6.0 (Microsoft, 2012) [downloadable,cached]
    # MS Visual Basic runtime
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended vb2run # MS Visual Basic 2 runtime (Microsoft, 1993) [downloadable]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended vb3run # MS Visual Basic 3 runtime (Microsoft, 1998) [downloadable]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended vb4run # MS Visual Basic 4 runtime (Microsoft, 1998) [downloadable]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended vb5run # MS Visual Basic 5 runtime (Microsoft, 2001) [downloadable]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended vb6run # MS Visual Basic 6 runtime sp6 (Microsoft, 2004) [downloadable,cached]
    # Visual C++
    # preinstalled WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended vcrun2003 # Visual C++ 2003 libraries (mfc71,msvcp71,msvcr71) (Microsoft, 2003) [downloadable]
    # preinstalled WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended vcrun2005 # Visual C++ 2005 libraries (mfc80,msvcp80,msvcr80) (Microsoft, 2011) [downloadable]
    # preinstalled WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended vcrun2008 # Visual C++ 2008 libraries (mfc90,msvcp90,msvcr90) (Microsoft, 2011) [downloadable,cached]
    # preinstalled WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended vcrun2010 # Visual C++ 2010 libraries (mfc100,msvcp100,msvcr100) (Microsoft, 2010) [downloadable]
    # preinstalled WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended vcrun2012 # Visual C++ 2012 libraries (atl110,mfc110,mfc110u,msvcp110,msvcr110,vcomp110) (Microsoft, 2012) [downloadable]
    # preinstalled WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended vcrun2013 # Visual C++ 2013 libraries (mfc120,mfc120u,msvcp120,msvcr120,vcomp120) (Microsoft, 2013) [downloadable]
    # preinstalled WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended vcrun2015 # Visual C++ 2015 libraries (concrt140.dll,mfc140.dll,mfc140u.dll,mfcm140.dll,mfcm140u.dll,msvcp140.dll,msvcp140_1.dll,msvcp140_atomic_wait.dll,vcamp140.dll,vccorlib140.dll,vcomp140.dll,vcruntime140.dll,vcruntime140_1.dll) (Microsoft, 2015) [downloadable,cached]
    # preinstalled WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended vcrun2017 # Visual C++ 2017 libraries (concrt140.dll,mfc140.dll,mfc140u.dll,mfcm140.dll,mfcm140u.dll,msvcp140.dll,msvcp140_1.dll,msvcp140_2.dll,msvcp140_atomic_wait.dll,vcamp140.dll,vccorlib140.dll,vcomp140.dll,vcruntime140.dll,vcruntime140_1.dll) (Microsoft, 2017) [downloadable]
    # preinstalled WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended vcrun2019 # Visual C++ 2015-2019 libraries (concrt140.dll,mfc140.dll,mfc140u.dll,mfcm140.dll,mfcm140u.dll,msvcp140.dll,msvcp140_1.dll,msvcp140_2.dll,msvcp140_atomic_wait.dll,msvcp140_codecvt_ids.dll,vcamp140.dll,vccorlib140.dll,vcomp140.dll,vcruntime140.dll,vcruntime140_1.dll (Microsoft, 2019) [downloadable,cached]
    # preinstalled WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended vcrun6sp6 # Visual C++ 6 SP6 libraries (with fixes in ATL and MFC) (Microsoft, 2004) [downloadable]
    # preinstalled WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended vcrun6    # Visual C++ 6 SP4 libraries (mfc42, msvcp60, msvcirt) (Microsoft, 2000) [downloadable,cached]
    # ? Failed WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended vjrun20       # MS Visual J# 2.0 SE libraries (requires dotnet20) (Microsoft, 2007) [downloadable]
    # 
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended xact # MS XACT Engine (32-bit only) (Microsoft, 2010) [downloadable,cached]
    # 64-bit only WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended xact_x64 # MS XACT Engine (64-bit only) (Microsoft, 2010) [downloadable,cached]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended xinput  # Microsoft XInput (Xbox controller support) (Microsoft, 2010) [downloadable,cached]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended xmllite # MS xmllite dll (Microsoft, 2011) [downloadable,cached]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended xna31   # MS XNA Framework Redistributable 3.1 (Microsoft, 2009) [downloadable]
    WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended xna40   # MS XNA Framework Redistributable 4.0 (Microsoft, 2010) [downloadable]
    # 
    # WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended mdac27 # Microsoft Data Access Components 2.7 sp1 (Microsoft, 2006) [downloadable,cached]
    # Hangs WINEARCH=win32 WINEPREFIX=~/win32 winetricks --unattended mdac28 # Microsoft Data Access Components 2.8 sp1 (Microsoft, 2005) [downloadable,cached]
    #
    WINEPREFIX=~/win32 wineserver -k -s; WINEPREFIX=~/win32 wineserver -k; WINEARCH=win32 WINEPREFIX=~/win32 wineboot -u; WINEPREFIX=~/win32 wine winecfg -v winxp;

```
You need to register these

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