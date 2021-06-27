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

Result for Commons Compress 1.20

```
Benchmark                                                 (format)   Mode  Cnt     Score     Error  Units
UnarchivingBenchmark.archiveBiggerFile                          7z  thrpt   25     2,226 ±   0,041  ops/s
UnarchivingBenchmark.unarchiveManySmallFiles                    7z  thrpt   25   424,671 ±   7,085  ops/s
UnarchivingBenchmark.unarchiveManySmallFilesMetaDataOnly        7z  thrpt   25   540,630 ±  11,525  ops/s
UnarchivingBenchmark.unarchiveSmallFile                         7z  thrpt   25  2645,689 ± 111,662  ops/s
```

Result for commit [ae2b27c](https://github.com/apache/commons-compress/commit/ae2b27cc011f47f0289cb24a11f2d4f1db711f8a)

```
Benchmark                                                 (format)   Mode  Cnt     Score    Error  Units
UnarchivingBenchmark.archiveBiggerFile                          7z  thrpt   25     2,257 ±  0,045  ops/s
UnarchivingBenchmark.unarchiveManySmallFiles                    7z  thrpt   25   308,499 ±  6,434  ops/s
UnarchivingBenchmark.unarchiveManySmallFilesMetaDataOnly        7z  thrpt   25   367,456 ± 11,419  ops/s
UnarchivingBenchmark.unarchiveSmallFile                         7z  thrpt   25  2718,670 ± 27,811  ops/s
```

Intermediate Conclusion:

While current master seems to be faster in the case of an archive with a single entry, we seem to take a 30% performance hit when parsing a file with many entries.

The I realized I might run into dead-code elimination. And that I should also measure with a more typical number of entries, say 100 rather than 10000. So I reran the test (and skipped 1.19 as the numbers were not that different from 1.20).

Also I realized I might win a few instructions be reducing checks that would now be performed twice - once during sanitization and once while reading the metadata, which lead to commit [c24ac00](https://github.com/apache/commons-compress/commit/c24ac00)

Re-Ran for Compress 1.20:

```
Benchmark                                                 (format)   Mode  Cnt     Score     Error  Units
UnarchivingBenchmark.unarchiveBiggerFile                        7z  thrpt   25     2,240 ±   0,044  ops/s
UnarchivingBenchmark.unarchiveManySmallFiles                    7z  thrpt   25   484,430 ±  20,104  ops/s
UnarchivingBenchmark.unarchiveManySmallFilesMetaDataOnly        7z  thrpt   25   521,307 ±  24,482  ops/s
UnarchivingBenchmark.unarchiveSmallFile                         7z  thrpt   25  2641,801 ± 170,265  ops/s
UnarchivingBenchmark.unarchiveSomeSmallFiles                    7z  thrpt   25  2534,367 ± 138,533  ops/s
UnarchivingBenchmark.unarchiveSomeSmallFilesMetaDataOnly        7z  thrpt   25  2917,551 ±  78,388  ops/s
```

Commit :

```
Benchmark                                                 (format)   Mode  Cnt     Score     Error  Units
UnarchivingBenchmark.unarchiveBiggerFile                        7z  thrpt   25     2,179 ±   0,060  ops/s
UnarchivingBenchmark.unarchiveManySmallFiles                    7z  thrpt   25   335,068 ±  17,502  ops/s
UnarchivingBenchmark.unarchiveManySmallFilesMetaDataOnly        7z  thrpt   25   377,475 ±   5,484  ops/s
UnarchivingBenchmark.unarchiveSmallFile                         7z  thrpt   25  2749,440 ±  48,986  ops/s
UnarchivingBenchmark.unarchiveSomeSmallFiles                    7z  thrpt   25  2474,742 ± 115,965  ops/s
UnarchivingBenchmark.unarchiveSomeSmallFilesMetaDataOnly        7z  thrpt   25  2826,266 ±  90,132  ops/s
```

Conclusion:

as expected the impact is a lot smaller if there are only 100 entries.