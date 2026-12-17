# LilShorty

**A short-link lookup API built with Go, Gin and MongoDB.**

LilShorty stores a link under a six-character key. A client submits a value, receives a generated key and uses that key to retrieve the original value as JSON. The client decides what to do with the result. The API does not issue an HTTP redirect.

## Run locally

Use a current Go toolchain and a local MongoDB instance. In [webserver.go](webserver.go), replace the placeholder passed to `ApplyURI` with `mongodb://127.0.0.1:27017`. Keep credentials out of source control.

The repository contains a standalone Go file. Initialize a module once in a fresh checkout, then start the server.

```sh
go mod init example.com/lilshorty
go mod tidy
go run webserver.go
```

Gin listens on `localhost:42069`. MongoDB stores documents in the **Links** collection of the **LilShorty** database.

## Try a round trip

```sh
curl -i -X POST http://localhost:42069/createShort/example.org
```

An illustrative response is `{"status":"URL shortened, key is: abcd12"}`. Substitute the returned key in the next request.

```sh
curl -i http://localhost:42069/short/abcd12
```

Expected JSON for that mapping is `{"status":"example.org"}`.

| Request | Expected result |
| --- | --- |
| Create a new value | 200 with a generated key in the status message |
| Submit the same value again | 409 conflict |
| Look up a stored key | 200 with the original value |
| Look up an unknown key | 404 |
| Database operation fails | 500 |

## Design notes

Each document holds a `Link` and a `Key`. The creation handler checks for a duplicate link, generates four letters and two digits, checks for a key collision and inserts the mapping. The lookup handler queries by key.

Two details matter if you extend this prototype.

- **Input format.** The link occupies one path segment. A full URL containing slashes can miss the route. A JSON request body would support complete URLs without relying on path encoding.
- **Concurrent writes.** Separate reads and inserts leave a race between requests. The current collision branch generates a replacement and returns before inserting it. Unique indexes and a bounded retry on duplicate keys would make creation reliable under contention.
