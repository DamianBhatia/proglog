# proglog

My exercises and notes from *Distributed Services with Go* by Travis Jeffery.

## Building an in-memory log

In `LetsGo`, each append assigns the next zero-based offset. A mutex protects the record slice so concurrent requests can safely append and read. Restarting the server clears the log.

Run `go run ./cmd` from `LetsGo` and try these requests in another terminal.

```sh
curl -X POST localhost:8080/ -d '{"record":{"value":"aGVsbG8="}}'
curl -X GET localhost:8080/ -d '{"offset":0}'
```

Go encodes byte slices as base64 in JSON. Here `aGVsbG8=` represents “hello”.

## Defining records with Protocol Buffers

In `StructureDataWithProtobuf`, the schema defines a record with a byte value and an unsigned 64-bit offset. The field numbers identify each field on the wire.

With Go and `protoc` installed, run these commands from that directory.

```sh
go install google.golang.org/protobuf/cmd/protoc-gen-go
make compile
```

The Makefile adds Go’s binary directory to the command’s PATH so `protoc` can find its Go plugin. The source-relative option places `log.pb.go` beside `log.proto`.
