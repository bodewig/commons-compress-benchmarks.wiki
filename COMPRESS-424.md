Microbenchmarking the impact of https://issues.apache.org/jira/browse/COMPRESS-424

```
java -jar target/benchmarks.jar de.samaflost.commons_compress.DecompressionBenchmark -pformat=bzip2 -i10 -wi 10
```

Result for commit [24e8bf8](https://github.com/apache/commons-compress/blob/34b75c6f0ac96df0221bfbd11cafdc62dc0baa79/src/main/java/org/apache/commons/compress/compressors/bzip2/BZip2CompressorInputStream.java):

```
DecompressionBenchmark.decompressBiggerFile     bzip2  thrpt  100     1.210 ±   0.047  ops/s
DecompressionBenchmark.decompressSmallFile      bzip2  thrpt  100  8546.398 ± 119.986  ops/s
```

Result for commit [ccf4ce76](https://github.com/apache/commons-compress/blob/ccf4ce767a6cc07f1a88a0c33393e394af3c328b/src/main/java/org/apache/commons/compress/compressors/bzip2/BZip2CompressorInputStream.java)

```
Benchmark                                    (format)   Mode  Cnt     Score    Error  Units
DecompressionBenchmark.decompressBiggerFile     bzip2  thrpt  100     1.248 ±  0.029  ops/s
DecompressionBenchmark.decompressSmallFile      bzip2  thrpt  100  8750.789 ± 44.909  ops/s
```

Result for commit [0c75ccec](https://github.com/apache/commons-compress/blob/0c75ccec267ce902ff36278ba928b4573f4fb937/src/main/java/org/apache/commons/compress/compressors/bzip2/BZip2CompressorInputStream.java)

```
Benchmark                                    (format)   Mode  Cnt     Score    Error  Units
DecompressionBenchmark.decompressBiggerFile     bzip2  thrpt  100     1.242 ±  0.027  ops/s
DecompressionBenchmark.decompressSmallFile      bzip2  thrpt  100  8596.558 ± 84.216  ops/s
```