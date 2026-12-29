# BootSpyWin93Ver

a lightweight windows hardware and boot logo detector with retro vibes

## what it does

- checks ur pc manufacturer model and windows version using wmi
- detects Wine and identifies it as "The Wine Project" with the model "Wine"
- detects Proton and identifies it as "Valve" with the model "Proton"
- matches ur brand (hp omen dell alienware lenovo thinkpad asus rog acer predator msi surface samsung razer gigabyte toshiba sony wine proton) and opens ur transparent boot logo png
- verifies the system files inside data/ in safe mode without opening any real exes
- all popups inside data/ are dark mode so ur eyes dont burn

## code

built in c# and powershell using wmi (`Win32_ComputerSystem` and `Win32_OperatingSystem`) plus `dwmapi.dll` for dark mode popups

## how to use

1. put everything in C:\BootSpyWin93Ver
2. run BootSpyWin93Ver.exe
3. cmd will pop up show ur specs check data/ and open ur boot logo automatically

## building

Run `make build` on a Mono-equipped system. The executable is .NET/Mono compatible,
including Wine environments.

## logo sources

- Wine: <https://media.codeweavers.com/pub/crossover/website/images/pages/wine/the-wine-project-logo-web-2020-01.png>
- Proton: <https://upload.wikimedia.org/wikipedia/commons/b/b1/ProtonLogo.jpg>
- Razer: <https://github.com/simple-icons/simple-icons/blob/develop/icons/razer.svg> (CC0 1.0)
- Bundled PNG fallbacks: official Wine project mark and the Wikimedia Commons Proton mark.
