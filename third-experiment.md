In TEE Private contact judge with timestamp+geohash data.

### SGX wake up
Private Reserved Memory size is 128MB (96MB is available for a programmer).

|SGX memory size|Init time|
|---|---|
|22 MB|122 ms|
|84 MB|394 ms|
|286 MB|2328 ms|
|1.3 GB|11 s|
|4.5GB|39 s|
|8.5GB|72 s|
|13.1 GB|111 s|

##### enclave.config.xml
```xml
22 MB: <StackMaxSize>0x40000</StackMaxSize><HeapMaxSize>0x100000</HeapMaxSize> 
84 MB: <StackMaxSize>0x1000000</StackMaxSize><HeapMaxSize>0x4000000</HeapMaxSize> 
286 MB: <StackMaxSize>0x1000000</StackMaxSize><HeapMaxSize>0x10000000</HeapMaxSize> 
1.3 GB :<StackMaxSize>0x1000000</StackMaxSize><HeapMaxSize>0x50000000</HeapMaxSize>
4.5 GB: <StackMaxSize>0x10000000</StackMaxSize><HeapMaxSize>0x100000000</HeapMaxSize> 
8.5 GB: <StackMaxSize>0x1000000</StackMaxSize><HeapMaxSize>0x200000000</HeapMaxSize>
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

Contact judge * is done after Report infection with the same client so his data is stored in SGX.
Report infection is to Store new data.

|SGX memory size|Client data size|Server Data size|Server loading|Client loading|Contact judge / *|Report infection|
|---|---|---|---|---|---|---|
|84 MB|4000|10000(0.19MB)|2 ms|(220 ms)|2 ms||
|84 MB|45000|10000(0.19MB)|2 ms|(270 ms)|17 ms||
|84 MB|100000|10000(0.19MB)|2 ms|(337 ms)|36 ms||
|84 MB|4000|100000(1.9MB)|2 ms|(270 ms)|3 ms||
|84 MB|45000|100000(1.9MB)|2 ms|(270 ms)|15 ms||
|84 MB|100000|100000(1.9MB)|2 ms|(326 ms)|39 ms||
|256 MB|45000|1000000(19MB)|582 ms|(286 ms)|6 ms / 6 ms|19 ms|
|256 MB|45000|1000000(19MB)|582 ms|(286 ms)|37 ms / 45 ms|37 ms|
|256 MB|100000|1000000(19MB)|576 ms|(334 ms)|82 ms / 104 ms|217 ms|
|1.3 GB|100000|1000000(19MB)|573 ms|(334 ms)|113 ms / 110 ms|223 ms|
|1.3 GB|4000|10000000(190MB)|14985 ms|(221 ms)|113 ms / 196 ms|1758 ms|
|1.3 GB|45000|10000000(190MB)|14985 ms|(269 ms)|1358 ms / 1352 ms|1799 ms|
|1.3 GB|100000|10000000(190MB)|14985 ms|(334 ms)|2872 ms / 2866 ms|1864 ms|
|8.5 GB|4000|100000000(1.9GB)|243531 ms|(236 ms)|437 ms / 435 ms|18058 ms|
|8.5 GB|45000|100000000(1.9GB)|243531 ms|(267 ms)|4244 ms / 4315 ms|18201 ms|
|8.5 GB|100000|100000000(1.9GB)|243531 ms|(328 ms)|9420 ms / 9552 ms|18309 ms|


|1.3 GB|4000|10000000(190MB)|14985 ms|(221 ms)|113 ms / 196 ms|1758 ms|のとき2回目におなじクエリを投げたら7msくらいになるけど，どこかでキャッシュが働いているの？なぞ