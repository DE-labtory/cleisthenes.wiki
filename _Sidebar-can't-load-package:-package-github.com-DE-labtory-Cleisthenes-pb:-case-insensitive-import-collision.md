## can't load package: package github.com/DE-labtory/Cleisthenes/pb: case-insensitive import collision

```
$ if [ “$TRAVIS_PULL_REQUEST” != “false” ]; then bash ./travis/run_on_pull_requests.sh; fi

bba/bba.go:11:2: case-insensitive import collision: “github.com/DE-labtory/cleisthenes” and “github.com/DE-labtory/Cleisthenes”

can’t load package: package github.com/DE-labtory/Cleisthenes/pb: case-insensitive import collision: “github.com/DE-labtory/Cleisthenes/pb” and “github.com/DE-labtory/cleisthenes/pb”

go test fail
```

When CI blow up with this error message. Then remove `vendor`, `go.mod`, `go.sum` files and `go mod init` again.

```
module github.com/DE-labtory/Cleisthenes

go 1.12

require (
	github.com/DE-labtory/iLogger v1.0.0
	github.com/golang/protobuf v1.3.1
	github.com/google/uuid v1.1.1
	github.com/klauspost/cpuid v1.2.1 // indirect
	github.com/klauspost/reedsolomon v1.9.1
	google.golang.org/grpc v1.20.1
)

```

When `go.mod` file declare `module github.com/DE-labtory/Cleisthenes` change this line into

```
module github.com/DE-labtory/cleisthenes # lowercase
```

then `go mod vendor` again