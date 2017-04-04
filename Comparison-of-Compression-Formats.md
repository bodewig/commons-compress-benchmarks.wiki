# Szenario

Running

```
java -jar target/benchmarks.jar compressSmall -pformat=bzip2,gz,xz,lzma,deflate,lz4-framed,snappy-framed -pconfig=speed,default,compression -i10 -wi 10
java -jar target/benchmarks.jar compressBig -pformat=bzip2,gz,xz,lzma,deflate,lz4-framed,snappy-framed -pconfig=speed,default,compression -i10 -wi 10
```

with Benchmark Code [53c6332](https://github.com/bodewig/commons-compress-benchmarks/commit/53c6332bc23cdae64e0275db8d3a21c48bdba3d6), Apache Commons Compress [f7e0a4a](https://github.com/apache/commons-compress/commit/f7e0a4a0212424edd1765d1abe66772af069dafb), java 

```
$ java -fullversion
java full version "1.8.0_121-b13"
```

on Stefan's notebook.

`small` is a 10k tar file that is also used for Apache Commons Compress' unit tests, `big` is the tarball of Apache Commons Compress (the tar archive, not the compressed one). Note the tarball will get downloaded during the first warmup iteration of each fork so the first iteration may be very slow.

## Compression

```Benchmark                                                        (format)   Mode  Cnt       Score      Error  Units

Benchmark                                                      (config)       (format)   Mode  Cnt       Score      Error  Units
CompressionBenchmark.compressSmallFile                              N/A          bzip2  thrpt  100     545,500 ±    7,288  ops/s
CompressionBenchmark.compressSmallFile                              N/A             gz  thrpt  100   13618,143 ±  422,870  ops/s
CompressionBenchmark.compressSmallFile                              N/A             xz  thrpt  100      76,826 ±    1,101  ops/s
CompressionBenchmark.compressSmallFile                              N/A           lzma  thrpt  100      77,291 ±    1,334  ops/s
CompressionBenchmark.compressSmallFile                              N/A        deflate  thrpt  100   12883,460 ±  230,300  ops/s
CompressionBenchmark.compressSmallFile                              N/A     lz4-framed  thrpt  100    2297,678 ±   46,454  ops/s
CompressionBenchmark.compressSmallFile                              N/A  snappy-framed  thrpt  100    7447,058 ±  171,514  ops/s
snappy.BlockLZ4CompressionBenchmark.compressSmallFile             speed            N/A  thrpt  100    4874,198 ±  129,986  ops/s
snappy.BlockLZ4CompressionBenchmark.compressSmallFile           default            N/A  thrpt  100    3455,133 ±   84,256  ops/s
snappy.BlockLZ4CompressionBenchmark.compressSmallFile       compression            N/A  thrpt  100    2701,975 ±   66,929  ops/s
snappy.RawSnappyCompressionBenchmark.compressSmallFile            speed            N/A  thrpt  100   12134,726 ±  253,003  ops/s
snappy.RawSnappyCompressionBenchmark.compressSmallFile          default            N/A  thrpt  100    8768,945 ±  188,279  ops/s
snappy.RawSnappyCompressionBenchmark.compressSmallFile      compression            N/A  thrpt  100    3076,843 ±  177,098  ops/s
```

```
Benchmark                                                       (config)       (format)   Mode  Cnt  Score    Error  Units
CompressionBenchmark.compressBiggerFile                              N/A          bzip2  thrpt  100  0,379 ±  0,010  ops/s
CompressionBenchmark.compressBiggerFile                              N/A             gz  thrpt  100  1,810 ±  0,025  ops/s
CompressionBenchmark.compressBiggerFile                              N/A             xz  thrpt  100  0,174 ±  0,004  ops/s
CompressionBenchmark.compressBiggerFile                              N/A           lzma  thrpt  100  0,175 ±  0,005  ops/s
CompressionBenchmark.compressBiggerFile                              N/A        deflate  thrpt  100  1,738 ±  0,028  ops/s
CompressionBenchmark.compressBiggerFile                              N/A     lz4-framed  thrpt  100  0,026 ±  0,001  ops/s
CompressionBenchmark.compressBiggerFile                              N/A  snappy-framed  thrpt  100  1,555 ±  0,056  ops/s
snappy.BlockLZ4CompressionBenchmark.compressBiggerFile             speed            N/A  thrpt  100  0,025 ±  0,001  ops/s
snappy.BlockLZ4CompressionBenchmark.compressBiggerFile           default            N/A  thrpt  100  0,022 ±  0,001  ops/s
snappy.BlockLZ4CompressionBenchmark.compressBiggerFile       compression            N/A  thrpt  100  0,015 ±  0,001  ops/s
snappy.RawSnappyCompressionBenchmark.compressBiggerFile            speed            N/A  thrpt  100  2,289 ±  0,036  ops/s
snappy.RawSnappyCompressionBenchmark.compressBiggerFile          default            N/A  thrpt  100  1,180 ±  0,075  ops/s
snappy.RawSnappyCompressionBenchmark.compressBiggerFile      compression            N/A  thrpt  100  0,555 ±  0,035  ops/s
```

## Decompression

```
Benchmark                                                      (config)       (format)   Mode  Cnt       Score      Error  Units
DecompressionBenchmark.decompressSmallFile                          N/A          bzip2  thrpt  100     674,382 ±    6,227  ops/s
DecompressionBenchmark.decompressSmallFile                          N/A             gz  thrpt  100  143484,098 ± 3778,053  ops/s
DecompressionBenchmark.decompressSmallFile                          N/A             xz  thrpt  100      84,067 ±    0,540  ops/s
DecompressionBenchmark.decompressSmallFile                          N/A           lzma  thrpt  100      84,184 ±    0,536  ops/s
DecompressionBenchmark.decompressSmallFile                          N/A        deflate  thrpt  100  148554,876 ± 3466,275  ops/s
DecompressionBenchmark.decompressSmallFile                          N/A     lz4-framed  thrpt  100    5189,783 ±   56,391  ops/s
DecompressionBenchmark.decompressSmallFile                          N/A  snappy-framed  thrpt  100   19028,580 ±  251,027  ops/s
snappy.RawSnappyDecompressionBenchmark.decompressSmallFile          N/A            N/A  thrpt  100   18256,510 ±  320,108  ops/s
```

```
Benchmark                                                       (config)       (format)   Mode  Cnt  Score    Error  Units
DecompressionBenchmark.decompressBiggerFile                          N/A          bzip2  thrpt  100  0,648 ±  0,011  ops/s
DecompressionBenchmark.decompressBiggerFile                          N/A             gz  thrpt  100  3,206 ±  0,123  ops/s
DecompressionBenchmark.decompressBiggerFile                          N/A             xz  thrpt  100  0,384 ±  0,004  ops/s
DecompressionBenchmark.decompressBiggerFile                          N/A           lzma  thrpt  100  0,366 ±  0,005  ops/s
DecompressionBenchmark.decompressBiggerFile                          N/A        deflate  thrpt  100  3,119 ±  0,116  ops/s
DecompressionBenchmark.decompressBiggerFile                          N/A     lz4-framed  thrpt  100  0,764 ±  0,014  ops/s
DecompressionBenchmark.decompressBiggerFile                          N/A  snappy-framed  thrpt  100  2,871 ±  0,119  ops/s
snappy.RawSnappyDecompressionBenchmark.decompressBiggerFile          N/A            N/A  thrpt  100  2,018 ±  0,055  ops/s
```