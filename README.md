# ms-context-manager

Serviço que cuida da documentação e do contexto dos repositórios do cliente e mantém o grafo de relações entre os serviços. Gera e mantém o `service.yaml` e os documentos de contexto no repositório do cliente, por meio do `sdk-writer`, e entrega as mudanças por Pull Request. Veja o [handoff](handoff/README.md) para escopo, decisões e pendências.

## Estado

Scaffold em Go: um servidor Chi sem rotas. A stack já está decidida, e o comportamento será especificado com o OpenSpec em [`openspec/`](openspec/).

## Pré-requisitos

- Go, na versão indicada em `go.mod`.

## Executar

```sh
go run .   # sobe o servidor HTTP na porta 8080
```

## Verificação

```sh
gofmt -l .
go vet ./...
go build -o /dev/null ./...   # compila sem gravar o binário no repo
go test ./...
```
