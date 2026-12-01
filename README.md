# nanyx.redis

A [Redis](https://redis.io) client for [Nanyx](https://github.com/nanyx-lang/nanyx), written in Nanyx over the `Tcp`
context a host provides: it runs under any host that provides `Tcp`, such as the console host and the HTTP host under
`nanyx run`. It speaks RESP, Redis's protocol, on bytes, counting each value's length in bytes, and makes a value a
string only when asked.

## Install

In a package:

```bash
nanyx install nanyx.redis
```

That adds `(package = "nanyx.redis", version = "0.1")` to the manifest's `dependencies`, locks the version in
`nanyx.lock` and downloads it. A script names it in an `::install` line instead:

```nanyx
::install nanyx.redis 0.1.1
```

## Use

A request handler under the HTTP host that counts its visits in Redis:

```nanyx
module main

import nanyx.redis/redis as redis

@entry
def main: [Async, Tcp] Request -> Response = { _ ->
  match redis.connect("localhost", 6379)
    | #some(client) ->
      def visits = redis.incr(client, "visits")
      redis.close(client)

      match visits
        | #some(n) -> Response.text(200, "Visit number {n}")
        | #redisError(message) -> Response.text(500, message)
        | _ -> Response.text(503, "Redis isn't answering")
    | _ -> Response.text(503, "Redis isn't running")
}
```

`redis.connect(host, port)` opens a connection. `get`, `set`, `setFor` (with an expiry), `delete`, `exists`, `incr` and
`expire`, the list functions `push`, `pop` and `range`, the hash functions `hset`, `hget` and `hgetAll`, and the set
functions `sadd`, `srem` and `smembers` send a command and read its reply. `getBytes` and `setBytes` keep values that aren't text, as they are; `get` gives
`#malformed` for one. `pipeline(client, commands)` sends several commands at once and gives their replies in order.
`command(client, ["PING"])` sends any other and gives the reply as it is, and `commandBytes` sends bytes. Each gives its
answer, or why there is none as a `RedisError`: `#connectionFailed` when the connection couldn't be made or failed,
`#redisError(message)` when Redis sent an error back, `#malformed` when the reply isn't what the command gives,
`#closed` when the server closed the connection, and `#cancelled` in a cancelled task. None of them crashes the
program.

`nanyx.redis/resp` encodes commands and replies and parses a reply from the bytes read so far, however they are cut.

## Testing without Redis

`nanyx.redis/fake` is a Redis kept in memory: `fake.serve(body)` runs `body` under a `Tcp` whose every connection it
answers, so code that uses the client is tested with no Redis running and no network:

```nanyx
::install nanyx.redis 0.1.1

import nanyx.redis/fake as fake
import nanyx.redis/redis as redis

def remember: [Async, Console, Tcp] () -> () = { _ ->
  match redis.connect("localhost", 6379)
    | #some(client) ->
      ignore(redis.set(client, "name", "Ada"))
      println(redis.get(client, "name"))
    | e -> println("{e}")
}

fake.serve(remember)

-- #some(Ada)
```

## Tests

`tests/run.sh` runs each script in `tests` with `nanyx run` and compares what it prints with its `.expected` file. The
scripts talk to `fake.serve`, so no Redis is needed, and CI runs them.

`examples/live.nyx` runs the same kind of checks against a real Redis on `127.0.0.1:6379`: strings, a missing key,
counters, lists, hashes, sets, errors Redis sends back, a value of every byte, a 300 KB value, a list of 1,000 items and a
pipeline. Given `fake`, it runs them against `fake.serve` instead, and the two print the same. It flushes the server's
database first. With Docker, from a directory holding `live.nyx` and a copy of this package as `nanyx.redis`:

```bash
docker run --rm -d -p 6379:6379 --name nyx-redis redis
nanyx run live.nyx
nanyx run live.nyx fake
docker stop nyx-redis
```

CI doesn't run it.
