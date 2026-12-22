# GORM ClickHouse Driver

Clickhouse support for GORM

[![test status](https://github.com/go-gorm/clickhouse/workflows/tests/badge.svg?branch=master "test status")](https://github.com/go-gorm/clickhouse/actions)

## Quick Start

You can simply test your connection to your database with the following:

```go
package main

import (
	"gorm.io/driver/clickhouse"
	"gorm.io/gorm"
)

type User struct {
	Name string
	Age  int
}

func main() {
	dsn := "clickhouse://gorm:gorm@localhost:9942/gorm?dial_timeout=10s&read_timeout=20s"
	db, err := gorm.Open(clickhouse.Open(dsn), &gorm.Config{})
	if err != nil {
		panic("failed to connect database")
	}

	// Auto Migrate
	db.AutoMigrate(&User{})
	// Set table options
	db.Set("gorm:table_options", "ENGINE=Distributed(cluster, default, hits)").AutoMigrate(&User{})

	// Set table cluster options
	db.Set("gorm:table_cluster_options", "on cluster default").AutoMigrate(&User{})

	// Insert
	db.Create(&User{Name: "Angeliz", Age: 18})

	// Select
	db.Find(&User{}, "name = ?", "Angeliz")

	// Batch Insert
	user1 := User{Age: 12, Name: "Bruce Lee"}
	user2 := User{Age: 13, Name: "Feynman"}
	user3 := User{Age: 14, Name: "Angeliz"}
	var users = []User{user1, user2, user3}
	db.Create(&users)
	// ...
}

```

## Advanced Configuration

Use a server certificate whose name matches the TLS hostname. Install the
issuing CA in the application's trust store, or supply a dedicated
`RootCAs` pool in the TLS configuration.

```go
package main

import (
    "crypto/tls"
    "time"

    driver "github.com/ClickHouse/clickhouse-go/v2"
    "gorm.io/driver/clickhouse"
    "gorm.io/gorm"
)

func openVerifiedDB(address, hostname, database, user, password string) (*gorm.DB, error) {
    conn := driver.OpenDB(&driver.Options{
        Addr: []string{address},
        Auth: driver.Auth{
            Database: database,
            Username: user,
            Password: password,
        },
        TLS: &tls.Config{
            MinVersion: tls.VersionTLS13,
            ServerName: hostname,
        },
        DialTimeout: 5 * time.Second,
    })
    db, err := gorm.Open(clickhouse.New(clickhouse.Config{Conn: conn}))
    if err != nil {
        _ = conn.Close()
    }
    return db, err
}
```

```go
package main

import (
  "gorm.io/driver/clickhouse"
  "gorm.io/gorm"
)

// refer to https://github.com/ClickHouse/clickhouse-go
var dsn = "clickhouse://username:password@host1:9000,host2:9000/database?dial_timeout=200ms&max_execution_time=60"

func main() {
  db, err := gorm.Open(clickhouse.New(click.Config{
    DSN: dsn,
    Conn: conn,                       // initialize with existing database conn
    DisableDatetimePrecision: true,   // disable datetime64 precision, not supported before clickhouse 20.4
    DontSupportRenameColumn: true,    // rename column not supported before clickhouse 20.4
    DontSupportEmptyDefaultValue: false,  // do not consider empty strings as valid default values
    SkipInitializeWithVersion: false, // smart configure based on used version
    DefaultGranularity: 3,            // 1 granule = 8192 rows
    DefaultCompression: "LZ4",        // default compression algorithm. LZ4 is lossless
    DefaultIndexType: "minmax",       // index stores extremes of the expression
    // the default engine if the driver does not determine an ENGINE or if one is not specified.
    DefaultTableEngineOpts: "ENGINE=MergeTree() ORDER BY tuple()", 
  }), &gorm.Config{})
}
```

### Debugging

In one terminal start clickhouse with the docker compose yaml.

```
docker compose up
```

Use `-tags debug` build flag for more debug output

```
go test -tags debug -v
```

Once clickhouse is running, you can:
```
docker exec -it gorm-test-clickhouse clickhouse-client
```

If you need an interactive clickhouse client for debugging.

Clean up with `docker compose rm -fsv`

---

Checkout [https://gorm.io](https://gorm.io) for details.
