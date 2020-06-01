IBD simulation using PG4 repository available at:

1. Generated 1000 IBD events with following macro:

```
/output/setRunNum 1 
/output/filename AD1_IBD.h5
/output/setRecordLevel 2

/geom/mode PROSPECT

/run/initialize 

/generator/module IBD
/generator/IBD/setAntinus true
/generator/IBD/power 85
/generator/IBD/spectrum Huber
/generator/IBD/fuel 1.0 0. 0. 0.
/generator/vertex/IBD

/run/beamOn 1000
```

2. Then run P2x Analysis package on build directory by using the following command:

```
./bin/CalcDetectorPulseResponse ../PROSPECT2x_Analysis/PulseCruncher/Config/Crunch_AD1_Production.cfg /home/andrea/PG4-build/AD1_IBD.h5 -c s000_f00001_ts1524019601
```