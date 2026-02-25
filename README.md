# nova_garage

Sistema de garagem do NOVA Framework. Spawn e guardar veículos, múltiplas garagens e integração com o sistema de veículos do core.

## Dependências

- **nova_core** (obrigatório)
- **oxmysql**

## Instalação

1. Coloca a pasta `nova_garage` em `resources/[nova]/`.
2. No `server.cfg`:

```cfg
ensure nova_core
ensure oxmysql
ensure nova_garage
```

3. Configura as garagens em `config.lua` (coordenadas, tipos, categorias).

## Configuração

Em `config.lua` e `locales.lua` definem-se garagens, pontos de spawn, labels e mensagens.

## Estrutura

- `client/main.lua` — menus e spawn de veículos
- `server/main.lua` — listagem e guardar veículos
- `config.lua` — garagens e opções
- `locales.lua` — textos
- `html/` — interface

## Documentação

[NOVA Framework Docs](https://github.com/NoVaPTdev).

## Licença

Parte do ecossistema NOVA Framework.
