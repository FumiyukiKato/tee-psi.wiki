## Datasize Limitation?
Available SGX memory size is 96MB.

Geohash data is an eight-digit hexadecimal number. (= 9B including `\n`)

96MB = 9B * 10e+7 = Geohash * 10000000 (10 million)

### experiment
##### Data Generator
```
$ python script/geohash_data_generator.py --num X --mode order
```
##### result

Relative values are important because they include a lot of communication time (proportional to the data).
More including some useless logs and data encryption.

|server data size|client data size|PSI time[ms]|Total time [ms]|
|---|---|---|---|
|100|100|0|2100|
|5000|100|1|2056|
|100|5000|8|14000|
|5000|5000|15|14000|

PSI execution time is 0~20ms, very fast in this magnitude.

