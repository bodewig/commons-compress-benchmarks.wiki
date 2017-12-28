Microbenchmarking the impact of https://issues.apache.org/jira/browse/COMPRESS-424

```
java -jar target/benchmarks.jar de.samaflost.commons_compress.DecompressionBenchmark -pformat=bzip2 -i10 -wi 10
```

Result for Commit [24e8bf8](https://github.com/apache/commons-compress/blob/34b75c6f0ac96df0221bfbd11cafdc62dc0baa79/src/main/java/org/apache/commons/compress/compressors/bzip2/BZip2CompressorInputStream.java):

```
DecompressionBenchmark.decompressBiggerFile     bzip2  thrpt  100     1.210 ±   0.047  ops/s
DecompressionBenchmark.decompressSmallFile      bzip2  thrpt  100  8546.398 ± 119.986  ops/s
```