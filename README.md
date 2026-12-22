# fiqua-market-snapshots

The public market data archive of fiqua, read at runtime by
`fiqua.market.MirrorMarketDataProvider` and
`fiqua.market.MirrorReferenceDataProvider` (the `mirror` preset). It keeps
slow or browser-blocked sources off the request path.

| Path | Contents |
| --- | --- |
| `archive/v<schema>/index.json` | The `ArchiveIndex`: each series, its months, its last settled day and its lost days |
| `archive/v<schema>/<series>/<YYYY-MM>.sqlite.gz` | One month of one series, a gzipped SQLite market data store |
| `archive/v<schema>/<series>/terms.sqlite.gz` | The terms of every bond a list series ever held |

The series are the U.S. Treasury par yield curve (`us-treasury-cmt`, from
`home.treasury.gov`) and the TreasuryDirect FedInvest list and end-of-day prices
of every marketable Treasury (`us-treasury-list`). fiqua's `Collect Market
Archive` workflow adds each weekday's new days.

Each fiqua release reads the folder of its own store schema. A folder of an
older schema gets no new days, unless it is the schema of the release that
fiqua's `.github/store-release-tag` names.

Served raw, with no credential, under:

    https://raw.githubusercontent.com/FabioNicotra/fiqua-market-snapshots/main/

Design notes: the "Collecting the archives" and "Reading the archives" sections
of `docs/market-data.md` in the fiqua repository.

The JSON snapshots that fiqua 0.5.0 read, and the one-month store slice that
fiqua 0.6.0 read (`store/`), are no longer published. They are kept in the git
history.
