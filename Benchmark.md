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

The following tests were executed a Mac Pro (late 2013) running High Sierra.

#### C

```
Run on (12 X 3500 MHz CPU s)
2018-06-28 18:07:22
----------------------------------------------------------------
Benchmark                         Time           CPU Iterations
----------------------------------------------------------------
BM_marshal_colfer                18 ns         18 ns   39264079
BM_unmarshal_colfer              69 ns         69 ns    9939370
BM_marshal_protobuf              67 ns         67 ns   10310038
BM_unmarshal_protobuf           103 ns        103 ns    6751022
BM_marshal_flatbuffers          126 ns        126 ns    5511160
BM_unmarshal_flatbuffers         14 ns         14 ns   50360075

flatc version 1.9.0 (Jun 27 2018 13:41:06)
libprotoc 3.6.0
Apple LLVM version 9.1.0 (clang-902.0.39.2)
Target: x86_64-apple-darwin17.6.0
```


#### Go

Ran with [gogo Protocol Buffers](https://github.com/gogo/protobuf) version 1.0.
```
name                        time/op
Marshal/colfer-12           73.2ns ± 0%
Marshal/protobuf-12         87.4ns ± 0%
Marshal/flatbuf-12           766ns ± 1%
Unmarshal/colfer-12          103ns ± 0%
Unmarshal/protobuf-12        125ns ± 0%
Unmarshal/flatbuf-12         161ns ± 0%
MarshalReuse/colfer-12      43.4ns ± 0%
MarshalReuse/protobuf-12    53.3ns ± 1%
MarshalReuse/flatbuf-12      328ns ± 0%
UnmarshalReuse/colfer-12    59.7ns ± 0%
UnmarshalReuse/protobuf-12  82.7ns ± 0%
UnmarshalReuse/flatbuf-12    121ns ± 0%

name                        alloc/op
Marshal/colfer-12            48.0B ± 0%
Marshal/protobuf-12          52.0B ± 0%
Marshal/flatbuf-12            472B ± 0%
Unmarshal/colfer-12          84.0B ± 0%
Unmarshal/protobuf-12        84.0B ± 0%
Unmarshal/flatbuf-12         84.0B ± 0%
MarshalReuse/colfer-12       0.00B     
MarshalReuse/protobuf-12     0.00B     
MarshalReuse/flatbuf-12      0.00B     
UnmarshalReuse/colfer-12     20.0B ± 0%
UnmarshalReuse/protobuf-12   20.0B ± 0%
UnmarshalReuse/flatbuf-12    20.0B ± 0%

name                        allocs/op
Marshal/colfer-12             1.00 ± 0%
Marshal/protobuf-12           1.00 ± 0%
Marshal/flatbuf-12            12.0 ± 0%
Unmarshal/colfer-12           2.00 ± 0%
Unmarshal/protobuf-12         2.00 ± 0%
Unmarshal/flatbuf-12          2.00 ± 0%
MarshalReuse/colfer-12        0.00     
MarshalReuse/protobuf-12      0.00     
MarshalReuse/flatbuf-12       0.00     
UnmarshalReuse/colfer-12      1.00 ± 0%
UnmarshalReuse/protobuf-12    1.00 ± 0%
UnmarshalReuse/flatbuf-12     1.00 ± 0%

go version go1.11beta1 darwin/amd64
libprotoc 3.6.0
flatc version 1.9.0 (Jun 27 2018 13:41:06)
```

Colfer version 2 [preview](https://github.com/pascaldekloe/colfer/tree/v2/go/bench/poc):

```
BenchmarkMarshalTo-12    	100000000	        18.0 ns/op
BenchmarkUnmarshal-12    	30000000	        42.0 ns/op
```


#### Java

```
20M marshals avg 62ns
20M marshals with buffer reuse avg 36ns
20M unmarshals avg 55ns
java version "11.0.2" 2019-01-15 LTS
```

#### JavaScript

```
marshal Colfer x 239,597 ops/sec ±0.68% (91 runs sampled)
unmarshal Colfer x 169,785 ops/sec ±0.15% (91 runs sampled)
marshal JSON x 214,498 ops/sec ±0.47% (87 runs sampled)
unmarshal JSON x 191,703 ops/sec ±0.15% (91 runs sampled)
node --version
v10.5.0
```


## Others

* @alecthomas's Go serialization benchmarks [GitHub](https://github.com/alecthomas/go_serialization_benchmarks)
* @eishay's JVM serializers [GitHub wiki](https://github.com/eishay/jvm-serializers/wiki)
* @smallnest's Golang Serializer Benchmark Comparison [GitHub](https://github.com/smallnest/gosercomp)