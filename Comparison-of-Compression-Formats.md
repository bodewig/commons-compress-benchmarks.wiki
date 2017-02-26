# Compression

Running 

```
java -jar target/benchmarks.jar CompressionBenchmark.compressSmallFile -pformat=bzip2,gz,xz,lzma,snappy-framed,deflate,lz4-framed
```

with Benchmark Code [f42add4](https://github.com/bodewig/commons-compress-benchmarks/commit/f42add46bba7aa87ba2511dec37bdc7130288740), Apache Commons Compress [7b5816d](https://github.com/apache/commons-compress/commit/7b5816d968d05236821832aecb071e891627ea4e), java 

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

Updated lz4 for Compress [1cdc162](https://github.com/apache/commons-compress/commit/1cdc1622ccc608487014a7f10d43d5784ce60037):

```
CompressionBenchmark.compressSmallFile  lz4-framed  thrpt  200  2381,332 ± 16,986  ops/s
CompressionBenchmark.compressSmallFile   lz4-block  thrpt  200  3711,544 ± 66,422  ops/s
```

Using benchmark [71b4268](https://github.com/bodewig/commons-compress-benchmarks/commit/71b42683cb7681b2ae84a05b47209c5636ef342e) for raw snappy:

```
RawSnappyCompressionBenchmark.compressSmallFile  thrpt  200  5482,130 ± 82,736  ops/s
```

# Decompression

Running 

```
java -jar target/benchmarks.jar DecompressionBenchmark.decompressSmallFile -pformat=bzip2,gz,xz,lzma,snappy-framed,deflate,lz4-framed
```

with Benchmark Code [1160be9](https://github.com/bodewig/commons-compress-benchmarks/commit/1160be90d413bac8853fa0c301d4955e0cdcd148), Apache Commons Compress [7b5816d](https://github.com/apache/commons-compress/commit/7b5816d968d05236821832aecb071e891627ea4e), java 

```
$ java -fullversion
java full version "1.8.0_121-b13"
```

on Stefan's notebook.

```
# Run complete. Total time: 01:03:20

Benchmark                                        (format)   Mode  Cnt       Score      Error  Units
DecompressionBenchmark.decompressSmallFile          bzip2  thrpt  200     627,729 ±    4,287  ops/s
DecompressionBenchmark.decompressSmallFile             gz  thrpt  200  135585,871 ± 2741,445  ops/s
DecompressionBenchmark.decompressSmallFile             xz  thrpt  200      78,335 ±    0,242  ops/s
DecompressionBenchmark.decompressSmallFile           lzma  thrpt  200      77,715 ±    0,468  ops/s
DecompressionBenchmark.decompressSmallFile  snappy-framed  thrpt  200   17559,706 ±   53,145  ops/s
DecompressionBenchmark.decompressSmallFile        deflate  thrpt  200  142193,357 ± 1954,500  ops/s
DecompressionBenchmark.decompressSmallFile     lz4-framed  thrpt  200    4679,107 ±   44,743  ops/s
```

Updated lz4 for Compress [1cdc162](https://github.com/apache/commons-compress/commit/1cdc1622ccc608487014a7f10d43d5784ce60037):

```
DecompressionBenchmark.decompressSmallFile  lz4-framed  thrpt  200   4662,563 ±  47,335  ops/s
DecompressionBenchmark.decompressSmallFile   lz4-block  thrpt  200  12703,480 ± 134,920  ops/s
```

Using benchmark [71b4268](https://github.com/bodewig/commons-compress-benchmarks/commit/71b42683cb7681b2ae84a05b47209c5636ef342e) for raw snappy:

```
RawSnappyDecompressionBenchmark.decompressSmallFile  thrpt  200  17678,263 ± 233,396  ops/s
```
