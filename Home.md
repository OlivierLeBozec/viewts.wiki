Welcome to the tstools wiki!
tstool is a bunch of tools that enables you to analyse pts, pcr and dts in a ts MPEG2 stream.  
Usually such rature are available with some professional tools : Manzanita, CMA Sencore...  
Unfortunatly "tstool" is an already existing package under Linux. I may consider to change its names.  

# qt tools
viewTS : show in graphical way the timestamp of a ts stream

[[https://github.com/OlivierLeBozec/tstools/blob/master/screenshots/pcrjitter.png|alt=octocat]]

[[https://github.com/OlivierLeBozec/tstools/blob/master/screenshots/pcrptsdts.png|alt=octocat]]

[[https://github.com/OlivierLeBozec/tstools/blob/master/screenshots/ptspcr.png|alt=octocat]]

# cli tools:
tsmap : to have a basic idea what there is in the file. And how packet are distributed within.  
tscheck : display selected timestamp and diff between consecutive timestamps can be done.  
tscut : use to reduce size of big ts. I use it to enclose some tests file in ts/.  

# Some commands that have been tested:
    ./tsmap ./ts/audio.ts -pidlist -pidmap

    ./tscheck ./ts/audio.ts -pidpcr 305 -dur -rate
    ./tscheck ./ts/audio.ts -pidpcr 305 -dump
    ./tscheck ./ts/audio.ts -pidpts 305 -dump
    ./tscheck ./ts/audio.ts -pidpcr 305 -pidpts 305 -diff
    ./tscheck ./ts/audio.ts -pidpcr 305 -jitter
    ./tscheck ./ts/audio.ts -pidpcr 305 -delta

# Roadmap:
Improve the CMakeList to put binary in right directory. Done  
Improve the CMakeList to include tests. Done  
Implement some tests using a test framework. Done with Google test framework. CTest?  

# long term Roadmap:
Implement a Qt app with QtChart to display some graph.  In progress.  
Be able to analyse a stream from a socket in live.  