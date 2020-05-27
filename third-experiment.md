In TEE Private contact judge with timestamp+geohash data.

### SGX wake up
Private Reserved Memory size is 128MB (96MB is available for a programmer).

|SGX memory size|Init time|
|---|---|
|22 MB|122 ms|
|84 MB|394 ms|
|286 MB|2328 ms|
|4.5GB|39 s|
|13.1 GB|111 s|

##### enclave.config.xml
```xml
22 MB:   <StackMaxSize>0x40000</StackMaxSize><HeapMaxSize>0x100000</HeapMaxSize> 
84 MB: <StackMaxSize>0x1000000</StackMaxSize><HeapMaxSize>0x4000000</HeapMaxSize> 
286 MB:   <StackMaxSize>0x1000000</StackMaxSize><HeapMaxSize>0x10000000</HeapMaxSize> 
4.5 GB: <StackMaxSize>0x10000000</StackMaxSize><HeapMaxSize>0x100000000</HeapMaxSize> 
13.1 GB: <StackMaxSize>0x10000000</StackMaxSize><HeapMaxSize>0x300000000</HeapMaxSize> 
```
### SGX calculation

1 data 
- geohash(9) + UNIX epoch(10) = 19 bytes

Client data 
- /per minute = 31 days * 24 hours * 60 minutes ~ 45000
- /per 10 minute = 4500

Server data
- infected people number = 10000 ~ 1000000
- infected people number * 50000 (should be fine-grain than above not infected people?)

|SGX memory size|Client data size|Server Data size|Server loading|Client loading|Contact judge|
|---|---|---|---|---|
|84 MB|4000|10000|2 ms|(220 ms)|2 ms|
|84 MB|45000|10000|2 ms|(270 ms)|17 ms|

