# Aion JSON RPC API Load Test

## 1. Overview

Used [bombardier](https://github.com/codesenberg/bombardier) for first-order load testing of the RPC server. Since I was only interested in the performance of the server itself and not the processing, I just used the [eth_getBlockByNumber](https://github.com/ethereum/wiki/wiki/JSON-RPC#eth_getblockbynumber) endpoint to perform the load tests. 

The following script was used to perform the test, with the `connections={c}` and `requests={r}` parameters adjusted per test.

```
bombardier \
--insecure \
--http1 \
--method=POST \
--body="{method: \"eth_getBlockByNumber\", params: [1, true]}" \
--print=i,p,r \
--connections={c} \
--latencies \
--requests={r} \
--header="Content-Type: application/json" \
http://localhost:8545
```

## 2. Test Results

RPC server settings across tests:
* ssl = false 
* cors = true
* stuck thread detector = enabled

### 2.1 Constrained Test 

Resource constriants:
* worker threads = 4
* io threads = 1 (undertow only)
* request queue size = 200 (undertow only)

||c=1, r=1000|c=20, r=1000|c=500, r=1000|
|---|---|---|---|
|Undertow| 812.38 / 100% | 1134.18 / 100% | 908.69 / 100% |
|NanoHttpd| 22.58 / 100% | 55.69 / 98% ** | 84.62 / 55% ** |

**Legend: [avg requests per sec processed / success rate %]**

** requests fail due to a combination of resource-busy due to blocking architecture & aggresive (2s) client timeout, but RPC server survives

### 2.2 Unconstrained Test 

Resource constriants (maximum for 4 core i7-7700HQ, 16gb):
* worker threads = 64
* io threads = 8 (undertow only)
* request queue size = Unbounded (undertow only)

||c=1, r=1000|c=20, r=1000|c=500, r=1000|
|---|---|---|---|
|Undertow| 974.22 / 100% | 4994.15 / 100% | 1795.54 / 100% |
|NanoHttpd| 22.63 / 100% | 430.26 / 100% ** | 421.41 / 56% ** |

**Legend: [avg requests per sec processed / success rate %]**

** requests fail due to a combination of resource-busy due to blocking architecture & aggresive (2s) client timeout, but RPC server survives

## 3. Test Run Details

### 3.1 Constrained Test 

Resource constriants:
* worker threads = 4
* io threads = 1 (undertow only)
* request queue size = 200 (undertow only)

#### 3.1.1 server=undertow, c=1, r=1000
```
Statistics        Avg      Stdev        Max
  Reqs/sec       812.38     369.25    1801.50
  Latency        1.23ms     1.08ms    13.98ms
  Latency Distribution
     50%     0.99ms
     75%     1.36ms
     90%     1.98ms
     95%     3.01ms
     99%     5.41ms
  HTTP codes:
    1xx - 0, 2xx - 1000, 3xx - 0, 4xx - 0, 5xx - 0
    others - 0
  Throughput:     3.65MB/s
```

#### 3.1.2 server=undertow, c=20, r=1000
```
Statistics        Avg      Stdev        Max
  Reqs/sec      1134.18     370.14    1852.26
  Latency       17.60ms    15.72ms   136.09ms
  Latency Distribution
     50%    15.04ms
     75%    18.42ms
     90%    22.99ms
     95%    27.66ms
     99%   121.83ms
  HTTP codes:
    1xx - 0, 2xx - 1000, 3xx - 0, 4xx - 0, 5xx - 0
    others - 0
  Throughput:     5.13MB/s
```

#### 3.1.3 server=undertow, c=500, r=1000
```
Statistics        Avg      Stdev        Max
  Reqs/sec       908.69    2134.81   11800.34
  Latency      163.87ms   289.24ms      1.09s
  Latency Distribution
     50%    73.85ms
     75%    87.15ms
     90%   173.64ms
     95%      1.07s
     99%      1.09s
  HTTP codes:
    1xx - 0, 2xx - 1000, 3xx - 0, 4xx - 0, 5xx - 0
    others - 0
  Throughput:     4.15MB/s
```

#### 3.1.4 server=nano, c=1, r=1000
```
Statistics        Avg      Stdev        Max
  Reqs/sec        22.58      19.03     261.76
  Latency       44.45ms     2.34ms    64.06ms
  Latency Distribution
     50%    43.99ms
     75%    44.03ms
     90%    44.12ms
     95%    47.99ms
     99%    55.96ms
  HTTP codes:
    1xx - 0, 2xx - 1000, 3xx - 0, 4xx - 0, 5xx - 0
    others - 0
  Throughput:   104.81KB/s
```

#### 3.1.5 server=nano, c=20, r=1000
```
Statistics        Avg      Stdev        Max
  Reqs/sec        55.69      62.98     798.02
  Latency      279.06ms      1.38s     10.00s
  Latency Distribution
     50%    44.00ms
     75%    44.03ms
     90%    47.95ms
     95%    51.89ms
     99%     10.00s
  HTTP codes:
    1xx - 0, 2xx - 984, 3xx - 0, 4xx - 0, 5xx - 0
    others - 16
  Errors:
    the server closed connection before returning the first response byte. Make sure the server returns 'Connection: close' response header before closing the connection - 16
  Throughput:   255.72KB/s
```

#### 3.1.6 server=nano, c=500, r=1000
```
Statistics        Avg      Stdev        Max
  Reqs/sec        84.62     486.51    8292.63
  Latency         5.06s      4.31s     12.07s
  Latency Distribution
     50%    49.17ms
     75%     10.04s
     90%     11.03s
     95%     11.06s
     99%     12.07s
  HTTP codes:
    1xx - 0, 2xx - 548, 3xx - 0, 4xx - 0, 5xx - 0
    others - 452
  Errors:
    the server closed connection before returning the first response byte. Make sure the server returns 'Connection: close' response header before closing the connection - 452
  Throughput:   243.86KB/s
```

### 3.2 Unconstrained Test 

Resource constriants (maximum for 4 core i7-7700HQ, 16gb):
* worker threads = 64
* io threads = 8 (undertow only)
* request queue size = Unbounded (undertow only)

#### 3.2.1 server=undertow, c=1, r=1000
```
Statistics        Avg      Stdev        Max
  Reqs/sec       974.22     332.05    1552.26
  Latency        1.02ms   505.69us    11.13ms
  Latency Distribution
     50%     0.88ms
     75%     1.27ms
     90%     1.58ms
     95%     1.76ms
     99%     2.44ms
  HTTP codes:
    1xx - 0, 2xx - 1000, 3xx - 0, 4xx - 0, 5xx - 0
    others - 0
  Throughput:     4.44MB
```

#### 3.2.2 server=undertow, c=20, r=1000
```
Statistics        Avg      Stdev        Max
  Reqs/sec      4994.15    1200.24    7950.19
  Latency        4.11ms     3.93ms    26.05ms
  Latency Distribution
     50%     2.91ms
     75%     4.67ms
     90%     8.71ms
     95%    12.31ms
     99%    20.01ms
  HTTP codes:
    1xx - 0, 2xx - 1000, 3xx - 0, 4xx - 0, 5xx - 0
    others - 0
  Throughput:    22.19MB/s
```

#### 3.2.3 server=undertow, c=500, r=1000
```
Statistics        Avg      Stdev        Max
  Reqs/sec      1795.54    1924.49   10939.57
  Latency      255.31ms   125.47ms   546.80ms
  Latency Distribution
     50%   230.51ms
     75%   354.20ms
     90%   442.62ms
     95%   486.35ms
     99%   522.54ms
  HTTP codes:
    1xx - 0, 2xx - 1000, 3xx - 0, 4xx - 0, 5xx - 0
    others - 0
  Throughput:     7.98MB
```

#### 3.2.4 server=nano, c=1, r=1000
```
Statistics        Avg      Stdev        Max
  Reqs/sec        22.63      18.43      76.09
  Latency       44.20ms     1.89ms    60.08ms
  Latency Distribution
     50%    43.99ms
     75%    44.03ms
     90%    44.09ms
     95%    44.35ms
     99%    48.08ms
  HTTP codes:
    1xx - 0, 2xx - 1000, 3xx - 0, 4xx - 0, 5xx - 0
    others - 0
  Throughput:    60.17KB/s
```

#### 3.2.5 server=nano, c=20, r=1000
```
Statistics        Avg      Stdev        Max
  Reqs/sec       430.26     219.33     902.10
  Latency       46.20ms     8.33ms   110.70ms
  Latency Distribution
     50%    44.02ms
     75%    44.31ms
     90%    48.09ms
     95%    52.08ms
     99%    98.83ms
  HTTP codes:
    1xx - 0, 2xx - 1000, 3xx - 0, 4xx - 0, 5xx - 0
    others - 0
  Throughput:     1.11MB/s
```

#### 3.2.6 server=nano, c=500, r=1000 
(requests fail due to a combination of resource-busy due to blocking architecture & aggresive (2s) client timeout, but RPC server survives)
```
Statistics        Avg      Stdev        Max
  Reqs/sec       421.41     541.87    1948.89
  Latency         1.00s   704.31ms      2.00s
  Latency Distribution
     50%   349.82ms
     75%      2.00s
     90%      2.00s
     95%      2.00s
     99%      2.00s
  HTTP codes:
    1xx - 0, 2xx - 563, 3xx - 0, 4xx - 0, 5xx - 0
    others - 437
  Errors:
    Post http://localhost:8545: net/http: request canceled (Client.Timeout exceeded while awaiting headers) - 437
  Throughput:   658.83KB/s
```



