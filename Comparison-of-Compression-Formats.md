Running 

```
java -jar target/benchmarks.jar CompressionBenchmark.compressSmallFile -pformat=bzip2,gz,xz,lzma,snappy-framed,deflate,lz4-framed
```

with Benchmark Code f42add4, Apache Commons Compress 7b5816d, java 

```
$ java -fullversion
java full version "1.8.0_121-b13"
```

on Stefan's notebook.

```
# Run complete. Total time: 00:50:39

Benchmark                                    (format)   Mode  Cnt      Score     Error  Units
CompressionBenchmark.compressSmallFile          bzip2  thrpt  200    550,701 ±   5,531  ops/s
CompressionBenchmark.compressSmallFile             gz  thrpt  200  13918,739 ± 166,634  ops/s
CompressionBenchmark.compressSmallFile             xz  thrpt  200     77,419 ±   0,512  ops/s
CompressionBenchmark.compressSmallFile           lzma  thrpt  200     76,961 ±   0,960  ops/s
CompressionBenchmark.compressSmallFile  snappy-framed  thrpt  200   4999,807 ±  82,572  ops/s
CompressionBenchmark.compressSmallFile        deflate  thrpt  200  12880,123 ± 188,352  ops/s
CompressionBenchmark.compressSmallFile     lz4-framed  thrpt  200   2384,789 ±  48,035  ops/s
```
