# eider-rpc

**JSON-RPC 2.0, gRPC and Connect for services written in [Eider](https://github.com/eider-lang/eider-lang).**

[JSON-RPC guide](docs/guide.md) · [JSON-RPC reference](docs/jsonrpc.md) · [gRPC and Connect](docs/grpc.md) · [Changelog](CHANGELOG.md)

> [!WARNING]
> **Alpha.** The API changes with Eider's minor versions. The client of a JSON-RPC service is still written by hand, one line a method.
> gRPC has no load balancing or name resolution, and there is no gRPC-Web.

- **A service is a trait.** Write plain typed functions; one call registers all of them. Parameters and results are decoded and encoded for
  you.
- **One definition, three protocols.** Define a service once and serve it over gRPC, Connect and JSON-RPC, on one port with your REST routes.
- **Works with existing `.proto` files.** The generator writes the messages, the server's handlers and a typed client.
- **All four gRPC call kinds,** with deadlines, metadata, compression and server reflection. The interop checks run against grpcurl and grpc-go.
- **Errors that say what is wrong.** A parameter of the wrong type is answered with its name and what was expected.

## Get started

```sh
eider new shop && cd shop
eider add rpc --git https://github.com/eider-lang/eider-rpc.git --version 0.12.0
eider add http --git https://github.com/eider-lang/eider-http.git --version 0.12.0
```

It grants rpc `clock`, `io`, `net` and `threads`, and [eider-http](https://github.com/eider-lang/eider-http), which serves it, the same and
`fs`. Then `import rpc.jsonrpc`.

## Examples

### A JSON-RPC service

```rust
import std.net
import std.task
import http.router
import http.server
import rpc.jsonrpc
import rpc.service

@[derive(Serialize, Deserialize)]
type Order = { product: String, amount: i64 }

trait Shop {
    fn total(self, o: Order) -> Result[i64, jsonrpc.Error]
    fn products(self) -> Result[i64, jsonrpc.Error]
}

type Prices = { cents: Map[String, i64] }

impl Shop for Prices {
    fn total(self, o: Order) -> Result[i64, jsonrpc.Error] {
        match self.cents.get(o.product) {
            Some(price) => Ok(price * o.amount)
            None => Err(jsonrpc.error(-32001, "no such product"))
        }
    }
    fn products(self) -> Result[i64, jsonrpc.Error] { Ok(self.cents.len() as i64) }
}

fn main() uses io, net, clock, threads {
    let mut cents: Map[String, i64] = Map.new()
    cents.insert(String.from("tea"), 250)
    let shop: dyn Shop = Prices(cents)

    let mut table = jsonrpc.table()
    service.mount_trait(inout table, "shop", shop)    // shop.total and shop.products
    let mut r = router.new()
    r.post("/rpc", jsonrpc.handler(table))
    let srv = server.listen(net.ipv4(127, 0, 0, 1, 8080), server.config()).unwrap()
    let stats = srv.serve(router.handler(r), task.root()).unwrap()
}
```

With `eider run main.ei` running:

```text
$ curl localhost:8080/rpc -H 'Content-Type: application/json' \
    -d '{"jsonrpc": "2.0", "id": 1, "method": "shop.total", "params": {"product": "tea", "amount": 3}}'
{"jsonrpc":"2.0","result":750,"id":1}
```

With `"amount": "x"` the answer is error -32602, with `amount: expected an integer, found a string`.

### Calling it

```rust
import std.net
import rpc.jsonrpc
import rpc.remote

@[derive(Serialize, Deserialize)]
type Order = { product: String, amount: i64 }

fn main() uses io, net, clock {
    let shop = remote.new(net.ipv4(127, 0, 0, 1, 8080), "/rpc")
    let total: Result[i64, jsonrpc.Error] = shop.call("shop.total", Order(String.from("tea"), 3))
    match total {
        Ok(cents) => print("3 tea: {cents} cents")    // 3 tea: 750 cents
        Err(e) => print("error {e.code}")
    }
}
```

[examples/kvstore](examples/kvstore) is a complete service with a REST route, graceful shutdown on SIGTERM, profiling endpoints and an
end-to-end test. For gRPC, start with [docs/grpc.md](docs/grpc.md).

## What is in the box

| Module | What it does |
|---|---|
| `rpc.jsonrpc` | The method table, batches and notifications, and the HTTP handler |
| `rpc.service` | Serves the methods of a trait |
| `rpc.remote`, `rpc.client` | A typed client of a JSON-RPC service, and the lower-level calls |
| `rpc.def` | A service definition for gRPC, Connect and JSON-RPC |
| `rpc.grpc`, `rpc.connect` | gRPC server and client, Connect server |
| `rpc.gen`, `rpc.reflection` | Code from `.proto` files, and gRPC server reflection |

## Limits

- JSON-RPC runs over HTTP `POST` only. A batch holds 100 calls by default, and its calls run one after another.
- `rpc.remote` opens a connection for each call.
- Not there for gRPC and Connect: load balancing and name resolution, the gRPC-Web and Connect GET variants, Connect envelope compression,
  zstd.

More in [JSON-RPC limits](docs/jsonrpc.md#limits) and [the guide's limits](docs/guide.md#limits-to-know).

## Development

```sh
sh scripts/build.sh    # fetch the dependencies, check every module
sh scripts/test.sh     # build, then run the tests and the examples' tests
```

Toolchains, offline builds and versions: [docs/development.md](docs/development.md).

## License

Copyright 2026 klxdev. Licensed under the [Apache License, Version 2.0](LICENSE).
Material from other projects, such as test data and code generated from their definitions,
stays under its own licence.
