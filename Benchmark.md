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
2018-02-13 13:42:36
----------------------------------------------------------------
Benchmark                         Time           CPU Iterations
----------------------------------------------------------------
BM_marshal_colfer                18 ns         18 ns   39285013
BM_unmarshal_colfer              72 ns         72 ns    9677598
BM_marshal_flatbuffers          135 ns        135 ns    5159198
BM_unmarshal_flatbuffers         15 ns         15 ns   45967652

flatc version 1.7.1 (Oct 27 2017)
libprotoc 3.5.1
```


#### Go

Ran with a snapshot of gogo protobuf from 13 February, 2018.
```
name                        time/op
Marshal/colfer-12           75.6ns ± 0%
Marshal/protobuf-12         84.5ns ± 0%
Marshal/flatbuf-12           754ns ± 1%
Unmarshal/colfer-12         96.9ns ± 0%
Unmarshal/protobuf-12        129ns ± 0%
Unmarshal/flatbuf-12         156ns ± 0%
MarshalReuse/colfer-12      45.7ns ± 0%
MarshalReuse/protobuf-12    51.3ns ± 0%
MarshalReuse/flatbuf-12      325ns ± 0%
UnmarshalReuse/colfer-12    57.3ns ± 0%
UnmarshalReuse/protobuf-12  84.8ns ± 0%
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

go version go1.10rc2 darwin/amd64
libprotoc 3.5.1
flatc version 1.7.1 (Oct 27 2017)
```


#### Java

```
20M marshals avg 62ns
20M marshals with buffer reuse avg 34ns
20M unmarshals avg 67ns
```


#### JavaScript

```
marshal Colfer x 197,269 ops/sec ±1.02% (84 runs sampled)
unmarshal Colfer x 354,110 ops/sec ±0.26% (89 runs sampled)
marshal JSON x 220,158 ops/sec ±0.40% (93 runs sampled)
unmarshal JSON x 207,980 ops/sec ±0.69% (91 runs sampled)
node --version
v8.9.4
```


## Others

* @alecthomas's Go serialization benchmarks [GitHub](https://github.com/alecthomas/go_serialization_benchmarks)
* @eishay's JVM serializers [GitHub wiki](https://github.com/eishay/jvm-serializers/wiki)