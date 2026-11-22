# Observabilidade

Estratégia para saber, a qualquer momento, **se o D-Link está no ar, se está rápido, se está dando erro e se está sendo usado**.

```mermaid
flowchart LR
    api["API (Express)<br/>expõe /metrics"] -- "a cada 30 s" --> alloy["Grafana Alloy<br/>(agente na EC2)"]
    node["Métricas da máquina<br/>(CPU, memória, disco)"] --> alloy
    alloy -- "remote write" --> cloud["Grafana Cloud<br/>Prometheus + dashboards + alertas"]
    synth["Synthetic Monitoring<br/>(teste externo)"] -- "HTTPS a cada 1 min" --> site["https://deaflink.duckdns.org/api/health"]
    synth --> cloud
```

## Os três sinais

| Sinal | Ferramenta | Onde ver |
|---|---|---|
| **Métricas da aplicação** | `prom-client` na API (`Server/lib/metricas.ts`) → Grafana Alloy → Grafana Cloud | Dashboard **D-Link — API** |
| **Métricas da máquina** | Integração "Linux Server" do Grafana Alloy | Dashboards da integração Linux no Grafana Cloud |
| **Disponibilidade** | Synthetic Monitoring do Grafana Cloud chamando `/api/health` de fora da AWS | *Testing & synthetics → Synthetics* |
| **Logs** | `console.error` nas rotas, guardados pelo PM2 | `pm2 logs dlink-api` na EC2 (ver [[Deploy]]) |

## Métricas da API

Definidas em `Server/lib/metricas.ts` e expostas em `GET /metrics`. Esse endereço **não é público**: o Nginx só repassa `/api` para a internet, então `/metrics` só é lido de dentro da EC2 pelo Alloy.

| Métrica | Tipo | Para que serve |
|---|---|---|
| `dlink_http_request_duration_seconds` | Histograma (por `method`, `route`, `status`) | Requisições por minuto, % de erros 5xx e tempo de resposta (p95) |
| `dlink_eventos_negocio_total` | Contador (por `evento`) | Cadastros (`cadastro_candidate`, `cadastro_company`), `login`, `vaga_publicada`, `vaga_encerrada`, `candidatura`, `candidatura_com_interprete`, `candidatura_approved`, `candidatura_rejected` |
| `dlink_process_*`, `dlink_nodejs_*` | Métricas padrão do Node.js | Memória, CPU e atraso do event loop |

A rota é registrada pelo **caminho** (`/api/jobs/:id/apply`) e não pela URL real (`/api/jobs/123/apply`), para não criar uma série nova a cada id.

## Dashboard

O dashboard está versionado em `monitoramento/grafana-dashboard.json` e é importado no Grafana (*Dashboards → New → Import*). Painéis:

- Requisições por minuto
- Erros do servidor (% de 5xx)
- Tempo de resposta p95 (acompanha o RNF01: menos de 5 s)
- Requisições por rota
- Eventos de negócio da última hora
- Memória da API e atraso do event loop

## Alertas

- **Site fora do ar:** o check do Synthetic Monitoring avisa por e-mail quando `/api/health` falha (apoia o RNF06, disponibilidade mínima de 90%).
- **Erros 5xx:** regra de alerta no Grafana quando a taxa de erros passa de 5% por 5 minutos.

## Como reproduzir

1. Criar uma conta gratuita no Grafana Cloud.
2. *Connections → Add new connection → Linux Server*: gerar o token e rodar na EC2 o comando de instalação do **Grafana Alloy** que a página mostra.
3. Colar no final de `/etc/alloy/config.alloy` o trecho de `monitoramento/alloy-dlink.alloy` (trocando o nome do `remote_write`) e rodar `sudo systemctl restart alloy`.
4. Importar `monitoramento/grafana-dashboard.json`.
5. Criar o check HTTP em *Testing & synthetics → Synthetics* para `https://deaflink.duckdns.org/api/health`.
