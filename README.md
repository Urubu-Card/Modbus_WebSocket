<a id="readme-top"></a>

<div align="center">

# Modbus WebSocket

**Monitoramento de CLPs em tempo real, direto no navegador.**

Aplicação Django que lê dados de controladores lógicos programáveis via protocolo Modbus
e transmite as leituras para a interface web por WebSocket, sem recarregar a página.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django_6-092E20?style=flat-square&logo=django&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-green?style=flat-square)

[Reportar bug](https://github.com/Urubu-Card/Modbus_WebSocket/issues) · [Sugerir melhoria](https://github.com/Urubu-Card/Modbus_WebSocket/issues)

</div>

<details>
<summary><b>Índice</b></summary>

1. [Sobre o projeto](#sobre-o-projeto)
2. [Destaques](#destaques)
3. [Arquitetura](#arquitetura)
4. [Tecnologias](#tecnologias)
5. [Estrutura do projeto](#estrutura-do-projeto)
6. [Começando](#começando)
7. [Configuração](#configuração)
8. [Uso](#uso)
9. [API](#api)
10. [Roadmap](#roadmap)
11. [Contribuindo](#contribuindo)
12. [Licença](#licença)
13. [Contato](#contato)

</details>

---

## Sobre o projeto

![Tela de monitoramento](docs/screenshot.png)

Em uma planta industrial, os dados dos CLPs normalmente ficam presos no supervisório
ou exigem software proprietário para serem visualizados. Este projeto nasceu como estudo
de uma alternativa aberta: ler os registradores de um CLP com **pymodbus** e entregar
esses valores para qualquer navegador em tempo real, usando **WebSocket** com
**Django Channels**.

O projeto também expõe uma **API REST** autenticada com **JWT**, o que permite que
outros sistemas consumam os mesmos dados.

<!-- COMPLETE: descreva o cenário que você testou (CLP real, simulador, quais variáveis) -->

## Destaques

- **Tempo real de verdade:** as leituras chegam ao navegador por WebSocket, sem polling e sem recarregar a página.
- **Protocolo industrial:** comunicação com CLPs via Modbus usando `pymodbus`.
- **Escalável:** Redis como *channel layer*, permitindo vários clientes conectados ao mesmo tempo.
- **API REST segura:** endpoints com Django REST Framework e autenticação JWT.
- **Servidor ASGI:** executado com Daphne, preparado para conexões assíncronas.

<p align="right">(<a href="#readme-top">voltar ao topo</a>)</p>

## Arquitetura

```
┌──────────┐   Modbus TCP   ┌────────────────┐   publish   ┌─────────┐
│   CLP    │ ◄────────────► │  services/     │ ──────────► │  Redis  │
│  (PLC)   │                │  (pymodbus)    │             │ (layer) │
└──────────┘                └────────────────┘             └────┬────┘
                                                                │
                                         ┌──────────────────────┘
                                         ▼
                              ┌─────────────────────┐   WebSocket   ┌────────────┐
                              │  monitor/ (Channels │ ────────────► │ Navegador  │
                              │  consumers, Daphne) │               │ (templates)│
                              └─────────────────────┘               └────────────┘
```

1. O módulo `services/` conecta no CLP e lê os registradores via Modbus.
2. As leituras são publicadas no Redis, que funciona como *channel layer*.
3. Os *consumers* do app `monitor/` recebem as mensagens e as enviam por WebSocket.
4. A página no navegador atualiza os valores assim que uma nova leitura chega.

## Tecnologias

| Camada | Tecnologia | Uso no projeto |
|---|---|---|
| Backend | Django 6 | Estrutura principal da aplicação |
| Tempo real | Django Channels, Daphne | WebSocket e servidor ASGI |
| Mensageria | Redis, channels-redis | Comunicação entre processos e clientes |
| Industrial | pymodbus | Leitura dos registradores do CLP |
| API | Django REST Framework, SimpleJWT | Endpoints REST com autenticação por token |
| Infra | Docker | Execução do Redis |
| Banco | SQLite | Banco padrão de desenvolvimento |

## Estrutura do projeto

```
Modbus_WebSocket/
├── core/               # settings, urls, asgi e configuração do Channels
├── monitor/            # app de monitoramento: views, consumers e rotas WebSocket
├── services/           # cliente Modbus e lógica de leitura do CLP
├── templates/          # páginas HTML
├── static/             # CSS e JavaScript do front-end
├── manage.py
├── requirements.txt
└── LICENSE
```

<p align="right">(<a href="#readme-top">voltar ao topo</a>)</p>

## Começando

### Pré-requisitos

- Python 3.12 ou superior
- Docker
- Um CLP com Modbus TCP acessível na rede **ou** um simulador Modbus

### Instalação

1. Clone o repositório
   ```bash
   git clone https://github.com/Urubu-Card/Modbus_WebSocket.git
   cd Modbus_WebSocket
   ```

2. Crie e ative um ambiente virtual
   ```bash
   python -m venv venv
   source venv/bin/activate        # Linux/macOS
   venv\Scripts\activate           # Windows
   ```

3. Instale as dependências
   ```bash
   pip install -r requirements.txt
   ```

4. Suba o Redis com Docker
   ```bash
   docker run -d --name my-redis -p 6379:6379 redis:latest
   ```

5. Aplique as migrações
   ```bash
   python manage.py migrate
   ```

## Configuração

### Redis (channel layer)

Em `core/settings.py`, o Channels precisa apontar para o Redis:

```python
CHANNEL_LAYERS = {
    "default": {
        "BACKEND": "channels_redis.core.RedisChannelLayer",
        "CONFIG": {"hosts": [("127.0.0.1", 6379)]},
    },
}
```

### Conexão com o CLP

<!-- COMPLETE: onde configurar IP, porta (padrão Modbus TCP: 502), unit id e registradores -->

| Parâmetro | Padrão | Descrição |
|---|---|---|
| Host do CLP | `COMPLETE` | Endereço IP do CLP |
| Porta | `502` | Porta Modbus TCP |
| Unit ID | `COMPLETE` | Identificador do escravo Modbus |
| Registradores | `COMPLETE` | Endereços lidos |

## Uso

Inicie o servidor:

```bash
python manage.py runserver
```

Com o Daphne instalado, o `runserver` já sobe em modo ASGI. Para rodar direto pelo Daphne:

```bash
daphne core.asgi:application
```

Acesse `http://127.0.0.1:8000` e a página de monitoramento passará a exibir as leituras do CLP.

## API

A API usa autenticação JWT. Primeiro obtenha um token e depois envie-o no cabeçalho
`Authorization: Bearer <token>`.

<!-- COMPLETE: confira as rotas reais em core/urls.py e monitor/urls.py -->

| Método | Rota | Descrição |
|---|---|---|
| `POST` | `/api/token/` | Gera o par de tokens (access e refresh) |
| `POST` | `/api/token/refresh/` | Renova o token de acesso |
| `GET` | `COMPLETE` | Retorna as leituras do CLP |

<p align="right">(<a href="#readme-top">voltar ao topo</a>)</p>

## Roadmap

- [x] Leitura de registradores via Modbus
- [x] Transmissão em tempo real por WebSocket
- [x] API REST com autenticação JWT
- [ ] Gráficos históricos das leituras
- [ ] Escrita de valores no CLP pela interface
- [ ] Alarmes por limite de valor
- [ ] `docker-compose.yml` para subir tudo com um comando

## Contribuindo

Sugestões e correções são bem-vindas.

1. Faça um fork do projeto
2. Crie uma branch (`git checkout -b feature/minha-feature`)
3. Faça commit das alterações (`git commit -m 'Adiciona minha feature'`)
4. Envie para a branch (`git push origin feature/minha-feature`)
5. Abra um Pull Request

## Licença

Distribuído sob a licença MIT. Veja [`LICENSE`](LICENSE) para mais informações.

## Contato

Eduardo da Silva Oliveira · [LinkedIn](https://www.linkedin.com/in/eduardo-da-silva-oliveira/) · [GitHub](https://github.com/Urubu-Card)

<p align="right">(<a href="#readme-top">voltar ao topo</a>)</p>
