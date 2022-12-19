# Performance Testing

## Active and Standby Mode

```
====== SET ======

  100000 requests completed in 1.43 seconds

  20 parallel clients

  3 bytes payload

  keep alive: 1

 

99.95% <= 1 milliseconds

100.00% <= 1 milliseconds

69930.07 requests per second

 

====== GET ======

  100000 requests completed in 1.23 seconds

  20 parallel clients

  3 bytes payload

  keep alive: 1

 

100.00% <= 0 milliseconds

81366.97 requests per second
```

## Redis Cluster Mode

```
8 Threads
50 Connections per thread
100000 Requests per client
ALL STATS
=========================================================================
Type Ops/sec Hits/sec Misses/sec Latency KB/sec
-------------------------------------------------------------------------
Sets 0.00 --- --- 0.00000 0.00
Gets 661280.29 661280.29 0.00 0.64500 47715.25
Waits 0.00 --- --- 0.00000 ---
Totals 661280.29 661280.29 0.00 0.64500 47715.25
GET       1.000        92.42

GET 1.800 99.04

GET 8.000 99.90

GET 77.000 99.99
```

