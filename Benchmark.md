Colfer's own benchmarks use the following 4 data samples.

```go
var testData = []*Colfer{
	{Key: 1234567890, Host: "db003lz12", Port: 389, Size: 452, Hash: 0x488b5c2428488918, Ratio: 0.99, Route: true},
	{Key: 1234567891, Host: "localhost", Port: 22, Size: 4096, Hash: 0x243048899c24c824, Ratio: 0.20, Route: false},
	{Key: 1234567892, Host: "kdc.local", Port: 88, Size: 1984, Hash: 0x000048891c24485c, Ratio: 0.06, Route: false},
	{Key: 1234567893, Host: "vhost8.dmz.example.com", Port: 27017, Size: 59741, Hash: 0x5c2408488b9c2489, Ratio: 0.0, Route: true},
}
```


### Results

The following tests were executed on `Linux 4.4.0-72-generic` with `clang version 3.8.0-2ubuntu4 (tags/RELEASE_380/final)`, `go version go1.8.1 linux/amd64`, `java version "1.8.0_131"`, `libprotoc 3.2.0` and `flatc version 1.6.0 (Apr 22 2017)`.

#### C

```
BENCH Colfer 10000000 marshals avg 21ns
BENCH Colfer 10000000 umarshals avg 67ns
BENCH FlatBuffers 10000000 marshals avg 475ns
BENCH FlatBuffers 10000000 unmarshals avg 14ns
```


#### Go

```
BenchmarkMarshal/colfer 	50000000	       128 ns/op	      48 B/op       1 allocs/op
BenchmarkMarshal/protobuf         	30000000	       146 ns/op	      52 B/op	       1 allocs/op
BenchmarkMarshal/flatbuf          	 3000000	      1272 ns/op	     472 B/op	      12 allocs/op
BenchmarkUnmarshal/colfer         	30000000	       152 ns/op	      84 B/op	       2 allocs/op
BenchmarkUnmarshal/protobuf       	20000000	       214 ns/op	      84 B/op	       2 allocs/op
BenchmarkUnmarshal/flatbuf        	20000000	       247 ns/op	      84 B/op	       2 allocs/op
BenchmarkMarshalReuse/colfer      	100000000	        56.2 ns/op	       0 B/op	       0 allocs/op
BenchmarkMarshalReuse/protobuf    	100000000	        71.0 ns/op	       0 B/op	       0 allocs/op
BenchmarkMarshalReuse/flatbuf     	10000000	       422 ns/op	       0 B/op	       0 allocs/op
BenchmarkUnmarshalReuse/colfer    	50000000	       106 ns/op	      20 B/op	       1 allocs/op
BenchmarkUnmarshalReuse/protobuf  	30000000	       157 ns/op	      20 B/op	       1 allocs/op
BenchmarkUnmarshalReuse/flatbuf   	20000000	       203 ns/op	      20 B/op	       1 allocs/op
```


#### Java

```
20M marshals avg 86ns
20M marshals with buffer reuse avg 50ns
20M unmarshals avg 105ns
```


## Others

* @alecthomas's Go serialization benchmarks [GitHub](https://github.com/alecthomas/go_serialization_benchmarks)
* @eishay's JVM serializers [GitHub wiki](https://github.com/eishay/jvm-serializers/wiki)