If there has been made changes to the proto file or this command has to be run:<br />
```bash
protoc --go_out=. --go_opt=paths=source_relative --go-grpc_out=. --go-grpc_opt=paths=source_relative grpc/interface.proto
```
This will update the other files in the proto folder. 



For good measure write:
```bash
go mod tidy
```
after.
