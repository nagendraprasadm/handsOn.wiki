- Note that all are approxmiations and are not perfect.


## Size

| Volume in Bytes | Power of 2 Bits | Value| Numeric Representation |
|--------|------|-----|----|
| 1000 | $2^{10}$ | 1 KB| 1 Thousand |
| $10^{6}$ |$2^{20}$ |  1 MB| 1 Million |
| $10^{9}$ | $2^{30}$ |1 GB| 1 Billion |
| $10^{12}$ | $2^{40}$ |1 TB| 1 Trillion |
| $10^{15}$ | $2^{50}$ | 1 PB|


## QPS


| QPS | Per Day | Per Month|
|-----|---------|----------|
| 1   | 86400 ~ 90k   | 2.5 M    |
|  0.4   |    36k      | 1 M |
| 4   | 90k* 4   | 10 M    |
| 40   | 90k * 40   | 100 M    |
| 400   | 90k * 400   | 1 B   |
| 12 (11.6) | 1 M | 30 M |

## Disk Read Comparison 

- 1 SSD = 10 memory, 1 HDD = 10 SSD
- Writes are 40 times more expensive than reads, therefore architect for scaling writes!

    | Disk Type | Size | Read Time |
    |-----------|------|---------- |
    | HDD       | 1 MB | $10^{6}$ ns/1000 $\mu s$/1 ms |
    | SDD       | 1 MB | $10^{5}$ ns/100 $\mu s$/0.1 ms |

## Memory

- Read 1 MB sequentially from memory      10,000   ns     =>  10 $\mu s$ => .01 ms/$10^{-2}$ ms

## Network

- 6-7 World wide trips per second.
- 1 GBPs Network

    | Data | $\mu s$ | m s | s |
    |------|---------|-----|---|
    | 1 KB | 10000 ($10^{4}$)  | 10  | 0.01 |
    | 1 MB | $10^{7}$| 10000 | 10 |



## References
- [Problems on Napkin](https://sirupsen.com/napkin/)
- [Simple Maths to Remember](https://github.com/donnemartin/system-design-primer#latency-numbers-every-programmer-should-know)
- [Interactive Latency](https://colin-scott.github.io/personal_website/research/interactive_latency.html)