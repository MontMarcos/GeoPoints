# GeoPoints

Aplicação web para cadastrar, buscar e visualizar pontos de interesse em um mapa interativo do Distrito Federal. O back-end é uma API em Python com Flask, e o mapa usa JavaScript com Leaflet.

Projeto de estudo. Parte do código foi fornecida pela Polícia Federal (SEGEO/DITEC), mas este não é um sistema oficial. As categorias (delegacia, posto de fronteira, local de ocorrência, posto avançado e outros) simulam um cenário de segurança pública.

## Funcionalidades

- Cadastro de pontos com um clique no mapa
- Exclusão de pontos
- Filtro por categoria e busca por nome ou descrição
- Contagem de pontos por categoria
- Exportação dos pontos em GeoJSON
- Busca de pontos próximos a uma coordenada, com distância calculada pela fórmula de Haversine (disponível só na API)
- Validação dos dados: campos obrigatórios, categoria, tamanho dos textos e limites geográficos do DF

## O que eu desenvolvi

A partir do código fornecido, implementei:

- Busca de pontos próximos, com cálculo de distância pela fórmula de Haversine
- Exportação dos pontos em GeoJSON
- Estatísticas por categoria

## Tecnologias

- **Back-end:** Python, Flask e SQLite
- **Front-end:** JavaScript, HTML, CSS e Leaflet
- **Mapa:** OpenStreetMap

## Como executar

Pré-requisitos: Python 3.10 ou superior e Git.

```bash
git clone https://github.com/MontMarcos/GeoPoints.git
cd GeoPoints
python -m venv .venv
source .venv/bin/activate    # no Windows: .venv\Scripts\activate
pip install -r requirements.txt
python route.py
```

Acesse `http://localhost:8083`. O mapa precisa de internet para carregar.

O servidor inicia em modo de depuração e aceita conexões da rede local. Use apenas para desenvolvimento.

## API

| Método | Rota | Descrição |
|---|---|---|
| GET | `/api/pontos` | Lista os pontos (filtros opcionais: `categoria` e `busca`) |
| POST | `/api/pontos` | Cadastra um ponto |
| GET | `/api/pontos/<id>` | Retorna um ponto |
| DELETE | `/api/pontos/<id>` | Exclui um ponto |
| GET | `/api/pontos/proximos` | Lista pontos próximos (`lat` e `lng` obrigatórios; `raio` em metros, padrão 1000) |
| GET | `/api/pontos/export/geojson` | Exporta todos os pontos em GeoJSON |
| GET | `/api/estatisticas` | Retorna o total de pontos por categoria |

Exemplo de cadastro:

```bash
curl -X POST http://localhost:8083/api/pontos \
  -H "Content-Type: application/json" \
  -d '{"nome": "Ponto de teste", "latitude": -15.7939, "longitude": -47.8828, "categoria": "outros"}'
```

## Estrutura

```
GeoPoints/
├── controller/controller.py   # Regras e respostas da API
├── data/data.py               # Acesso ao SQLite
├── utils/geo_utils.py         # Cálculo de distâncias
├── static/                    # CSS, JavaScript e imagens
├── views/mapa.tpl             # Página do mapa
└── route.py                   # Rotas e inicialização
```

## Próximos passos

- Editar pontos pela API e pelo mapa
- Adicionar testes automatizados

## Licença

Licença MIT, com direitos autorais de SEGEO/DITEC/PF. Consulte o arquivo [LICENSE](LICENSE).
