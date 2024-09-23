### Books gPRC

The GetBooks gRPC service is designed to retrieve detailed information about a list books based on the books unique identifier. This service enables clients to request and receive book information in a structured and efficient manner using gRPC.

#### Service Name
BookGrpc

#### Method
```yaml
service BookGrpc {
    rpc GetBooks (ListBookRequest) returns (BooksResponse);
}
```
#### Request
The client sends a request containing a list of Book IDs to get detailed information about a set of books.
```yaml
message BookRequest {
    string id = 1;
}

message ListBookRequest {
    repeated BookRequest bookRequests = 1;
}
```
#### Response
The service responds with information about the requested books.
```yaml
message BookResponse {
    string id = 1;
    string name = 2;
    string unitPrice = 3;
}

message NotFoundBookResponse {
    string id = 1;
}

message BooksResponse {
    repeated BookResponse bookResponses = 1;
    repeated NotFoundBookResponse notFoundBookResponses = 2;
}
```

### Code

The code for **mos-books-grpc** can be found at [code](https://github.com/HammerheadShark666/mos-books-grpc)