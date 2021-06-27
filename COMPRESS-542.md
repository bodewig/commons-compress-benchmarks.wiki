microbenchmarking the overhead of sanity checking a few things before accepting 7z's metadata in order to address https://issues.apache.org/jira/browse/COMPRESS-542:

```
java -jar target/benchmarks.jar UnarchivingBenchmark -pformat=7z
```

Result for Commons Compress 1.20

```
```

Result for commit [ae2b27c](https://github.com/apache/commons-compress/commit/ae2b27cc011f47f0289cb24a11f2d4f1db711f8a)

```
```
