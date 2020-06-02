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

Logfile at logs/CalcDetectorPulseResponse_log.txt. Output is AD1_IBD_DetSim.h5 which is equivalent to data's phys-pulse.

3. Run P2X's AnalyzeCalibrated by using the following command:

```
./bin/AnalyzeCalibrated /home/andrea/PG4-build/AD1_IBD_DetSim.h5 ./ ../PROSPECT2x_Analysis/Analysis/AnalyzerConfig/AD1_IBD_2020.cfg -p -c s000_f00001_ts1524019601
```

The output is AD1_IBD_2020.root which has P2kIBDPLugin containing all matched pulses, IBD reconstruction efficiency is ~89/1000

4. Re-run all steps above for 10k PG4 events to get 1k IBD reconstructed candidates.

5. For reactor-off dataset, run 3. with the corresponding -c flag in file name.

| Dataset       | N. of Reconstructed IBD's         | 
| ------------- |:-------------:| 
| s000_f00001_ts1524019601     | 27  | 
| s000_f00002_ts1524020072     | 35  |   
| s000_f00003_ts1524021346     | 8   |    
| s000_f00004_ts1524021591     | 228 |
| s000_f00005_ts1524025242     | 241 |
| s000_f00006_ts1524028859     | 263 |
| s000_f00007_ts1524032479     | 240 |
| s000_f00008_ts1524036099     | 244 |
| s000_f00009_ts1524039745     | 274 |
| Total                        | 1560|

