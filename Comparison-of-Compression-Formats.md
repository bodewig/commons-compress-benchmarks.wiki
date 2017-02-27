# Szenario

Running

```
java -jar target/benchmarks.jar compressSmall -pformat=bzip2,gz,xz,lzma,deflate,lz4-framed,lz4-block,snappy-framed
#java -jar target/benchmarks.jar compressBig -pformat=bzip2,gz,xz,lzma,deflate,lz4-framed,lz4-block,snappy-framed
```

with Benchmark Code [71b4268](https://github.com/bodewig/commons-compress-benchmarks/commit/71b42683cb7681b2ae84a05b47209c5636ef342e), Apache Commons Compress [1cdc162](https://github.com/apache/commons-compress/commit/1cdc1622ccc608487014a7f10d43d5784ce60037), java 

```
$ java -fullversion
java full version "1.8.0_121-b13"
```

on Stefan's notebook.

## Compression

```
Benchmark                                                        (format)   Mode  Cnt       Score      Error  Units
CompressionBenchmark.compressSmallFile                              bzip2  thrpt  200     543,382 ±    5,260  ops/s
CompressionBenchmark.compressSmallFile                                 gz  thrpt  200   14351,058 ±  125,505  ops/s
CompressionBenchmark.compressSmallFile                                 xz  thrpt  200      77,838 ±    0,476  ops/s
CompressionBenchmark.compressSmallFile                               lzma  thrpt  200      79,059 ±    0,703  ops/s
CompressionBenchmark.compressSmallFile                            deflate  thrpt  200   13279,939 ±  114,770  ops/s
CompressionBenchmark.compressSmallFile                         lz4-framed  thrpt  200    2453,730 ±   37,910  ops/s
CompressionBenchmark.compressSmallFile                          lz4-block  thrpt  200    3686,529 ±   68,325  ops/s
CompressionBenchmark.compressSmallFile                      snappy-framed  thrpt  200    4911,070 ±   96,385  ops/s
snappy.RawSnappyCompressionBenchmark.compressSmallFile                N/A  thrpt  200    5456,936 ±   98,065  ops/s
```

## Decompression

```
Benchmark                                                        (format)   Mode  Cnt       Score      Error  Units
DecompressionBenchmark.decompressSmallFile                          bzip2  thrpt  200     700,894 ±    5,136  ops/s
DecompressionBenchmark.decompressSmallFile                             gz  thrpt  200  145961,344 ± 2158,094  ops/s
DecompressionBenchmark.decompressSmallFile                             xz  thrpt  200      78,362 ±    2,138  ops/s
DecompressionBenchmark.decompressSmallFile                           lzma  thrpt  200      77,956 ±    1,686  ops/s
DecompressionBenchmark.decompressSmallFile                        deflate  thrpt  200  149659,902 ± 2460,734  ops/s
DecompressionBenchmark.decompressSmallFile                     lz4-framed  thrpt  200    5044,606 ±   59,667  ops/s
DecompressionBenchmark.decompressSmallFile                      lz4-block  thrpt  200   12534,194 ±  278,787  ops/s
DecompressionBenchmark.decompressSmallFile                  snappy-framed  thrpt  200   17990,404 ±  169,259  ops/s
snappy.RawSnappyDecompressionBenchmark.decompressSmallFile            N/A  thrpt  200   17508,908 ±  172,211  ops/s
```

