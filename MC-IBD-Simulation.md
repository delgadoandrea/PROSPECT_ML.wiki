IBD simulation using PG4 repository available at:

1. Generated 1000 IBD events with following macro:
`/output/setRunNum 1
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

/run/beamOn 1000`