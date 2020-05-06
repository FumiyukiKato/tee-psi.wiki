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

Relative values are important because they include a lot of communication time (up to 5 seconds at most).
More including some useless logs and data encryption.

|server data size|client data size|time|
|---|---|---|
|1000|1000||