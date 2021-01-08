Filter NIT and PAT sections from MPTS recording

```
!#/bin/bash

set -x
set -e
 
TS_FILES=./*.ts
for ts in $TS_FILES
do
    dvbsnoop/src/dvbsnoop -s ts -tssubdecode -N 100 -pd 4 -nph -if $ts 16 > $ts.raw.nit
    dvbsnoop/src/dvbsnoop -s ts -tssubdecode -N 10 -pd 4 -nph -if $ts 0 > $ts.raw.pat
done
```
