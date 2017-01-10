Colfer's own benchmarks use the following 4 data samples.

```go
var testData = []*Colfer{
	{Key: 1234567890, Host: "db003lz12", Port: 389, Size: 452, Hash: 0x488b5c2428488918, Ratio: 0.99, Route: true},
	{Key: 1234567891, Host: "localhost", Port: 22, Size: 4096, Hash: 0x243048899c24c824, Ratio: 0.20, Route: false},
	{Key: 1234567892, Host: "kdc.local", Port: 88, Size: 1984, Hash: 0x000048891c24485c, Ratio: 0.06, Route: false},
	{Key: 1234567893, Host: "vhost8.dmz.example.com", Port: 27017, Size: 59741, Hash: 0x5c2408488b9c2489, Ratio: 0.0, Route: true},
}
```

### Numbers

The tests were executed on a MacBook Pro (Retina, 15-inch, Mid 2014).


#### C

```
BENCH Colfer 10000000 marshals avg 15ns
BENCH Colfer 10000000 umarshals avg 56ns
BENCH FlatBuffers 10000000 marshals avg 402ns
BENCH FlatBuffers 10000000 unmarshals avg 8ns
```


#### Go

```
BenchmarkMarshal/colfer-8       20000000                65.9 ns/op            48 B/op          1 allocs/op
BenchmarkMarshal/protobuf-8     20000000                81.4 ns/op            52 B/op          1 allocs/op
BenchmarkMarshal/flatbuf-8       2000000               701 ns/op             472 B/op         12 allocs/op
BenchmarkUnmarshal/colfer-8     20000000                94.3 ns/op            84 B/op          2 allocs/op
BenchmarkUnmarshal/protobuf-8           10000000               128 ns/op              84 B/op          2 allocs/op
BenchmarkUnmarshal/flatbuf-8            10000000               152 ns/op              84 B/op          2 allocs/op
BenchmarkMarshalReuse/colfer-8          50000000                36.7 ns/op             0 B/op          0 allocs/op
BenchmarkMarshalReuse/protobuf-8        30000000                48.4 ns/op             0 B/op          0 allocs/op
BenchmarkMarshalReuse/flatbuf-8          5000000               294 ns/op               0 B/op          0 allocs/op
BenchmarkUnmarshalReuse/colfer-8        20000000                62.7 ns/op            20 B/op          1 allocs/op
BenchmarkUnmarshalReuse/protobuf-8      20000000                92.5 ns/op            20 B/op          1 allocs/op
BenchmarkUnmarshalReuse/flatbuf-8       10000000               119 ns/op              20 B/op          1 allocs/op
```

#### Java

```
20M marshals avg 63ns
20M marshals with buffer reuse avg 37ns
20M unmarshals avg 65ns
```



## Others

* @alecthomas's Go serialization benchmarks [GitHub](https://github.com/alecthomas/go_serialization_benchmarks)
* @eishay's JVM serializers [GitHub wiki](https://github.com/eishay/jvm-serializers/wiki)