# pokedex
this is a pokdex built on go, using key value store redis as database

## run locally
```bash
cat poke.redis | redis-cli
```

```bash

# start redis server
redis-server
```

```bash
# run the app
go run main.go
```

## test
```bash
# send curl request
curl http://localhost:8080/water
```
