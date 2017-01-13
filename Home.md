Welcome to the tstools wiki!
tstool is a bunch of tools that enables you to analyse pts, pcr and dts in a ts MPEG2 stream.  
Usually such feature are available with some professional tools : Manzanita, CMA Sencore...  
Unfortunatly "tstool" is an already existing package under Linux. I may consider to change its names.  

A set of google tests is implemented in this project for the libs.

# compile
To compile first import in Qt top level CMakeLists.txt. It will generate two static libs, the cli tools and a binary for google tests.
Visual can also be used with proper CMake generator.

Use Qt5.7 with mandatory QChart.
Then for the Qt app, import the qt_tstools/viewTS.pro. It will generate the viewTS app.

# qt tools
viewTS : show in graphical way the timestamp of a ts stream

[[https://github.com/OlivierLeBozec/tstools/blob/master/screenshots/pcrjitter.png|alt=octocat]]

[[https://github.com/OlivierLeBozec/tstools/blob/master/screenshots/pcrptsdts.png|alt=octocat]]

[[https://github.com/OlivierLeBozec/tstools/blob/master/screenshots/ptspcr.png|alt=octocat]]

# cli tools:
tsmap : to have a basic idea what there is in the file. And how packet are distributed within.  
tscheck : display selected timestamp and diff between consecutive timestamps can be done.  
tscut : use to reduce size of big ts. I use it to enclose some tests file in ts/.  

# Some commands
    ./tsmap ./ts/audio.ts -pidlist -pidmap

    ./tscheck ./ts/audio.ts -pidpcr 305 -dur -rate
    ./tscheck ./ts/audio.ts -pidpcr 305 -dump
    ./tscheck ./ts/audio.ts -pidpts 305 -dump
    ./tscheck ./ts/audio.ts -pidpcr 305 -pidpts 305 -diff
    ./tscheck ./ts/audio.ts -pidpcr 305 -jitter
    ./tscheck ./ts/audio.ts -pidpcr 305 -delta