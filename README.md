# matrix-multiplication

In 2021 I tried to build the fastest concurrent matrix multiplication I could in Go. It came down to one question: what should each goroutine do? I tried four answers and raced them against a plain sequential version.

| Approach | Each goroutine works out | All 16 cores | 1 core |
| --- | --- | ---: | ---: |
| Sequential | no goroutines | 1,756 ms | |
| 1 | one element of the result | 368 ms | 1,149 ms |
| **2** | **one row of the result** | **64 ms** | 626 ms |
| 3 | one column of the result | 107 ms | 620 ms |
| 3b | one partial matrix, all added together | 2,784 ms | 8,070 ms |

These are median times from five runs, multiplying a 1000 x 1024 matrix by a 1024 x 1200 one on an M4 Max in December 2026.

### What I learned

- **More goroutines isn't faster.** Approach 1 starts 1.2 million of them, and each one does very little. Approach 2 starts 1,000 and is almost six times faster.
- **Sharing is expensive.** In 3b every goroutine adds to the same matrix using atomics, and it ends up slower than no concurrency at all.
- **Memory layout matters too.** Approaches 1, 2 and 3 flip the second matrix first, so each goroutine reads along rows instead of jumping between them. That's a big part of why they beat the sequential version even on one core.

The program checks every result against the sequential one.

### How to run

You need Go installed. The timings will be different on your machine.

```
go run matMulFinal.go
```

`misc` has earlier versions, including one that compares different numbers of CPUs.
