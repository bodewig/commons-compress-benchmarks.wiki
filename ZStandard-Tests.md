I'll rerun the full tests once 1.16 is stable. The tests are run on a different machine than the ones from https://github.com/bodewig/commons-compress-benchmarks/wiki/Comparison-of-Compression-Formats so take the timings with a grain of salt.

```
java -jar target/benchmarks.jar de.samaflost.commons_compress.CompressionBenchmark -pformat=zstd -i10 -wi 10
java -jar target/benchmarks.jar de.samaflost.commons_compress.DecompressionBenchmark -pformat=zstd -i10 -wi 10
```

```
Benchmark                                    (format)   Mode  Cnt      Score     Error  Units
CompressionBenchmark.compressBiggerFile          zstd  thrpt  100     14.804 ±    0.441  ops/s
CompressionBenchmark.compressSmallFile           zstd  thrpt  100  20929.235 ±  382.153  ops/s
DecompressionBenchmark.decompressBiggerFile      zstd  thrpt  100     42.414 ±    0.836  ops/s
DecompressionBenchmark.decompressSmallFile       zstd  thrpt  100  31837.056 ± 1184.553  ops/s
```