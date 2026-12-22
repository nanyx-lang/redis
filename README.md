# nanyx.redis

A [Redis](https://redis.io) client for [Nanyx](https://github.com/nanyx-lang/nanyx), written in Nanyx over the `Tcp`
context a host provides: it runs under any host that provides `Tcp`, such as the console host and the HTTP host under
`nanyx run`. It speaks RESP, Redis's protocol, on bytes, counting each value's length in bytes, and makes a value a
string only when asked. It is tested with Redis 8.

## Install

In a package:

```bash
nanyx install nanyx.redis
```

That adds `(package = "nanyx.redis", version = "0.5")` to the manifest's `dependencies`, locks the version in
`nanyx.lock` and downloads it. A script names it in an `::install` line instead:

```nanyx
::install nanyx.redis 0.5.0
```

## Use

Code that uses Redis requires the `Redis` context, and `connect` provides it. A request handler under the HTTP host that
counts its visits:

```nanyx
::install nanyx.redis 0.5.0
::host nanyx.http.host

module main

import nanyx.redis/redis as redis & (Redis, RedisError)

def countVisit: [Async, Redis] () -> #some(int) | RedisError = {
  redis.incr("visits")
}

@entry
def main: [Async, Tcp] Request -> Response = { _ ->
  match redis.connect("localhost", 6379) { countVisit() }
    | #some(#some(n)) -> Response.text(200, "Visit number {n}")
    | #some(#redisError(message)) -> Response.text(500, message)
    | _ -> Response.text(503, "Redis isn't answering")
}
```

`get`, `set`, `setFor` (with an expiry), `delete`, `exists`, `incr` and `expire`, the list functions `push`, `pop` and
`range`, the hash functions `hset`, `hget` and `hgetAll`, and the set functions `sadd`, `srem` and `smembers` send a
command and read its reply. `getBytes` and `setBytes` keep values that aren't text, as they are; `get` gives `#malformed`
for one. `pipeline(commands)` sends several commands at once and gives their replies in order. `command(["PING"])` sends
any other and gives the reply as it is, and `commandBytes` sends bytes.

Each gives its answer, or why there is none as a `RedisError`: `#connectionFailed` when the connection couldn't be made
or failed, `#redisError(message)` when Redis sent an error back, `#malformed` when the reply isn't what the command
gives, `#closed` when the server closed the connection, `#timeout` when `connect` waited too long for one, and
`#cancelled` in a cancelled task. None of them crashes the program.

`redis.connect(host, port) { ... }` runs a function with `Redis`, and gives what it gives as `#some`, or why there is no
connection. Under the HTTP host the connection is kept from one request to the next. Once the function is done, what it
left on the connection is undone with `RESET`: an open `MULTI`, watched keys, a subscription, a `SELECT` or an `AUTH`.
Redis has `RESET` since 6.2; with an older server each call opens a connection. A request that crashes closes its
connection. The host lends at most 10 connections at once to the same server, and a call that waits too long for one is
`#timeout`, so do slow work that needs no Redis outside the function.

`redis.open(host, port)` opens a connection for a program that keeps its own: `redis.using(client) { ... }` runs a
function with `Redis` over it, and `redis.close(client)` closes it.

`nanyx.redis/resp` encodes commands and replies and parses a reply from the bytes read so far, however they are cut.

## Testing without Redis

`nanyx.redis/fake` is a Redis kept in memory: `fake.serve(body)` runs `body` under a `Tcp` whose every connection it
answers, so code that uses the client is tested with no Redis running and no network:

```nanyx
::install nanyx.redis 0.5.0

import (
  nanyx.redis/fake as fake
  nanyx.redis/redis as redis
)

fake.serve {
  ignore(
    redis.connect("localhost", 6379) {
      ignore(redis.set("name", "Ada"))
      println(redis.get("name"))
    }
  )
}

-- #some(Ada)
```

A test can also provide a `Redis` of its own, which answers as the test needs:

```nanyx
@test
def `a visit Redis fails to count is an error` = {
  use Redis(sendCommands = { _ -> #closed })
  assert(countVisit() == #closed)
}
```

## Tests

`nanyx test .` runs the package's tests, in `tests`, with no server: they check RESP, and the client against the fake.
The test host has no network, so the tests that need a real Redis are scripts, in `tests/live`: `tests/run.sh` runs each
with `nanyx run` and compares what it prints with its `.expected` file, as CI does. They flush the server's database:

```bash
docker run --rm -d -p 6379:6379 --name nyx-redis redis:8
tests/run.sh
docker stop nyx-redis
```
