Welcome to the leverage_cycles wiki!

Before running "R CMD build leverageCycles" make sure to delete the .o files in the src directory. This project is 10 years old and built on x86. All the latest R stuff is x64, so you will get a compiler error that looks something like this otherwise:

`$ R CMD INSTALL leverageCycles`
`* installing to library 'C:/Users/19132/AppData/Local/R/win-library/4.3'`
`* installing *source* package 'leverageCycles' ...`
`** using staged installation`
`** libs`
`using C++ compiler: 'G__~1.EXE (GCC) 12.3.0'`
`C:\rtools43\x86_64-w64-mingw32.static.posix\bin\nm.exe: RcppExports.o: file format not recognized`
`C:\rtools43\x86_64-w64-mingw32.static.posix\bin\nm.exe: main.o: file format not recognized`
`C:\rtools43\x86_64-w64-mingw32.static.posix\bin\nm.exe: model.o: file format not recognized`
`g++ -std=gnu++17 -shared -s -static-libgcc -o leverageCycles.dll tmp.def RcppExports.o main.o model.o`
`-LC:/rtools43/x86_64-w64-mingw32.static.posix/lib/x64 -LC:/rtools43/x86_64-w64-mingw32.static.posix/lib -LC:/PROGRA~1/R/R-43~1.2/bin/x64 -lR`
`RcppExports.o: file not recognized: file format not recognized`
`collect2.exe: error: ld returned 1 exit status`
no DLL was created
ERROR: compilation failed for package 'leverageCycles'
* removing 'C:/Users/19132/AppData/Local/R/win-library/4.3/leverageCycles'