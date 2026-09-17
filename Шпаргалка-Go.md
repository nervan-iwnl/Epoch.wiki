Перед командами — переменные окружения из [[Окружение разработки]]: без них подхватится старый Go 1.23.

## Тесты

```bash
go test ./...
go test -race ./...
go test -run TestName -v ./services/identity/...
go test -count=1 ./...                         # без кэша результатов
go test -cover ./services/identity/...
```

`-race` на Windows нужен cgo и gcc — он в `D:\msys\mingw64\bin`.

## Бенчмарки и профили

```bash
go test -bench . -benchmem ./services/identity/...
go test -bench . -cpuprofile cpu.out ./services/identity/...
go tool pprof -http=:8081 cpu.out
```

## Проверки

```bash
go vet ./...
go mod tidy
go version                                     # должно быть go1.27.1
```

## Taskfile

После [#2](https://github.com/nervan-iwnl/Epoch/issues/2) команды проекта — через `task`:

```bash
task --list
task build
task test
task lint
```
