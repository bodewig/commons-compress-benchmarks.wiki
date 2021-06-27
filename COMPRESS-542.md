microbenchmarking the overhead of sanity checking a few things before accepting 7z's metadata in order to address https://issues.apache.org/jira/browse/COMPRESS-542:

```
java -jar target/benchmarks.jar UnarchivingBenchmark -pformat=7z
```

Result for Commons Compress 1.19

```
Benchmark                                                 (format)   Mode  Cnt     Score     Error  Units
UnarchivingBenchmark.archiveBiggerFile                          7z  thrpt   25     2,217 ±   0,036  ops/s
UnarchivingBenchmark.unarchiveManySmallFiles                    7z  thrpt   25   422,435 ±  10,393  ops/s
UnarchivingBenchmark.unarchiveManySmallFilesMetaDataOnly        7z  thrpt   25   519,355 ±  17,592  ops/s
UnarchivingBenchmark.unarchiveSmallFile                         7z  thrpt   25  2622,039 ± 121,856  ops/s
```

I must admit I expected reading the entries to have a bigger impact :-)

Result for Commons Compress 1.19

```
```

Result for commit [ae2b27c](https://github.com/apache/commons-compress/commit/ae2b27cc011f47f0289cb24a11f2d4f1db711f8a)

```
Benchmark                                                 (format)   Mode  Cnt     Score    Error  Units
UnarchivingBenchmark.archiveBiggerFile                          7z  thrpt   25     2,257 ±  0,045  ops/s
UnarchivingBenchmark.unarchiveManySmallFiles                    7z  thrpt   25   308,499 ±  6,434  ops/s
UnarchivingBenchmark.unarchiveManySmallFilesMetaDataOnly        7z  thrpt   25   367,456 ± 11,419  ops/s
UnarchivingBenchmark.unarchiveSmallFile                         7z  thrpt   25  2718,670 ± 27,811  ops/s
```

Conclusion:

