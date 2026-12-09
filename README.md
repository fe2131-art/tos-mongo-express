# mongo-express for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for
[mongo-express](https://github.com/mongo-express/mongo-express)
— a web-based MongoDB administration UI — for
TerraMaster NAS devices running TOS 7.0+.

Single container. This is an admin UI, not a
MongoDB server: your own MongoDB server is
required. Before first use, edit
`mongodb-url.txt` in the app folder to your
connection URL and restart; until that server is
reachable the app waits and the page does not
open. Sign in as `admin` with the password
generated on first start and saved as `.password`
in the app folder; no credential is packaged.
Packaged from the official Docker Hub image,
`mongo-express:1.0.2-20-alpine3.19`
(amd64 + arm64).

## License

mongo-express is released under the **MIT**
license; see `upstream-LICENSE.txt`.

## First run

It serves plain HTTP and handles MongoDB
credentials and data, so use it only on a trusted
LAN and never expose it to the internet. The
first download is about 62 MB.

## Package contents

The submitted package
(`mongo-express-fe2131art.tar.gz`, one per
architecture) contains `config.ini`,
`docker-compose.yml`,
`mongo-express-fe2131art.lang` and
`mongo-express-fe2131art.svg`. Run
`python3 build_packages.py` to rebuild both
architecture archives deterministically into
`dist/`; the rebuild is byte-identical to the
submitted packages.
