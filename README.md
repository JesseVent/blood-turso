# blood-turso

A [Turso](https://turso.tech) and libSQL client for the [Blood](https://github.com/anomalyco/blood) language. It plugs into Blood's `sql` library, so code written for `sql.Db` runs on Turso unchanged.

> **Early.** Built for Blood 0.0.28, which is pre-alpha and changes often. Tested against `libsql-server` and Turso Cloud.

## Use it

`package.blood` (put the commit you want in `COMMIT_SHA`, then run `blood pkg lock`):

```blood
Package {
    name: "app"
    entry: "app.main"
    deps: [
        Dep { name: "turso", source: .Git { url: "https://github.com/JesseVent/blood-turso.git", rev: "COMMIT_SHA", path: "turso" }, caps: [.Clock, .Fs, .Net, .Process, .Random, .Scheduler] }
        Dep { name: "http", source: .Blood, caps: [.Clock, .Fs, .Net, .Process, .Random, .Scheduler] }
        Dep { name: "sql", source: .Blood, caps: [.Clock] }
        Dep { name: "tls.awslc", source: .Blood, caps: [.Fs, .Random], allow_ffi: true }
    ]
    grants: [
        Grant { via: ["turso", "http", "schedule"], source: .Blood, caps: [.Clock] }
        Grant { via: ["turso", "http", "tls"], source: .Blood, caps: [.Fs] }
        Grant { via: ["turso", "http", "tls.io"], source: .Blood, caps: [.Fs, .Net] }
    ]
}
```

`main.blood`:

```blood
namespace app

@derive(sql.Row)
struct Item { id: i64, name: str }

fn save(name: str) -> Item needs { sql.Db } fails { sql.Error } {
    sql"INSERT INTO items(name) VALUES ($name) RETURNING id, name".returning_one<Item>()?
}

pub fn main() fails { sql.Error, std.sys.IoError } {
    provide { std.sys.Host } {
        let config = turso.Config {
            url: std.sys.Env.var("TURSO_DATABASE_URL") ?? "",
            token: std.sys.Env.var("TURSO_AUTH_TOKEN") ?? "",
        }
        provide { std.tasks.PoolTasks, http.DnsLookup, tls.awslc.Sys, tls.awslc.Live, http.Client.Live, turso.Open(config) } {
            let _ = sql.exec("CREATE TABLE IF NOT EXISTS items(id INTEGER PRIMARY KEY, name TEXT)", [])?
            let item = save("first")?
            std.sys.Stdio.write_out("saved ${item.name} as ${item.id}\n")?
        }
    }
}
```

Set `TURSO_DATABASE_URL` (`libsql://...`) and `TURSO_AUTH_TOKEN`, then `blood run`.

`http.Client.Live` allows only HTTPS to public addresses. For a server on your own machine, use `http.Client.Reactor(http.ClientReactorConfig { allow_http: true, allow_private_ips: true })`.

In tests, provide `sql.sqlite.Memory` instead of `turso.Open` and nothing touches the network. [`timelog/`](timelog/) does this.

## What to expect

- **Nothing is retried.** After `Timeout` or `Connection` on a write, it may or may not have run. After `Connection` from a commit, the same is true of the whole transaction.
- **Keep transactions short.** Turso ends one that stays open for about 5 seconds. You then get `sql.Error.Transaction` and none of it is applied. Each statement checks that its transaction is still open, so a late write cannot commit alone.
- **One task per transaction.** An overlapping call on the same transaction fails with `Transaction`.
- **Batches use one request** and stop at the first failure, but are not atomic. Neither is `exec_script`. Use `sql.tx` for that.
- **Error messages** from the server are in `turso.ServerErrors.last()`, because `sql.Error` has only the kind.

Not supported: embedded replicas, offline sync, and migrations that switch `PRAGMA foreign_keys`.

## Example: an uptime monitor

[`uptime/`](uptime/) is a complete app in one small program. It watches websites, tells you when one goes down, and keeps the history in Turso.

```sh
blood build uptime.main -o bin/uptime
bin/uptime run                       # http://localhost:8090
bin/uptime install SETTINGS_FILE     # Mac only: start at login, restart after a crash
```

`SETTINGS_FILE` is a shell file that exports `TURSO_DATABASE_URL` and `TURSO_AUTH_TOKEN`.

- **Add sites** on the page: one address, a pasted list, or the websites on a GitHub account's own repositories.
- **Each site has a page** with its response time over 24 hours, 7 or 30 days, and its outages.
- **Down means two failures in a row.** A first failure is checked again after 10 seconds. You get one alert when a site goes down and one when it comes back.
- **If the database cannot be reached,** nothing is recorded or announced.

It watches up to 50 sites, to stay inside Turso's free plan. The page has no login, so it listens on this machine only and refuses changes sent from any other website.

(`uptime` alone runs the command built into macOS and Linux, so use `bin/uptime`.)

## Example: a shared time log

```sh
blood build timelog.main -o ./timelog-bin
./timelog-bin start "write docs"
./timelog-bin report
```

## Develop

```sh
docker run --rm -p 127.0.0.1:18080:8080 ghcr.io/tursodatabase/libsql-server
TURSO_TEST_URL=http://127.0.0.1:18080 blood test
```

Without `TURSO_TEST_URL`, the two live tests pass without checking anything. They drop and create tables, so use an empty database.

MIT licence.
