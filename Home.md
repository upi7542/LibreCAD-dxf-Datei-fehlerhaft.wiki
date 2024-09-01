Welcome to the LibreCAD-dxf-Datei-fehlerhaft wiki!

I use LibreCad in this version:
Version: 2.2.0-rc1
Compiler: GNU GCC 4.9.1
Created on: Feb 16 2018
Qt Version: 5.4.1
Boost Version: 1.53.0
System: Windows

After I have created a design, I save the result as a dxf file.

When I want to open the same file again, it is not loaded correctly.

I compared my file with a sample file and found that important lines were missing in my file:
$HANDSEED
5
20000
9
After I inserted these in the right place in my file, my file can now be loaded correctly.

There is apparently a program error in my version of LibreCad when saving the dxf file.

It would be very helpful to fix this error.
![fehlende-Befehlszeilen-im-Dateiheader](https://github.com/user-attachments/assets/111b4ba1-987d-4a6d-9434-e7d19c84c402)

