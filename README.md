# Projeto de Monitoramento — Observabilidade Full-Stack do PING.COM com Zabbix 7.0 LTS

**Instituição:** Instituto Federal da Paraíba (IFPB) — Campus João Pessoa  
**Curso / Disciplina:** Administração de Sistemas Abertos  
**Professor:** Leonidas Lima  
**Período Letivo:** 2026.2  

## Integrantes da Equipe
- **Francisco Farias do Nascimento** — Matrícula: `20251380001`
- **Kalel Aleksander Nery Bezerra** — Matrícula: `20251380030`

---

## Sumário
1. [Visão Geral do Projeto](#visão-geral-do-projeto)
2. [Arquitetura e Topologia de Monitoramento](#arquitetura-e-topologia-de-monitoramento)
3. [Detalhamento dos Hosts, Serviços e Itens Monitorados](#detalhamento-dos-hosts-serviços-e-itens-monitorados)
4. [Etapas Executadas e Resoluções Técnicas](#etapas-executadas-e-resoluções-técnicas)
5. [Fluxo de Monitoramento Web com JWT (Web Scenario)](#fluxo-de-monitoramento-web-com-jwt-web-scenario)
6. [Triggers e Alertas Configurados](#triggers-e-alertas-configurados)
7. [Guia de Validação e Testes](#guia-de-validação-e-testes)
8. [Comandos Úteis de Diagnóstico e Operação](#comandos-úteis-de-diagnóstico-e-operação)

---

## Visão Geral do Projeto

Este projeto implementa a observabilidade ponta a ponta da aplicação **PING.COM** (Node.js + Express + SQLite atrás de proxy reverso Nginx) utilizando **Zabbix 7.0 LTS** como plataforma central de monitoramento. A arquitetura cobre desde a telemetria do sistema operacional e dos serviços locais até a validação funcional e autenticada da API:

- **Monitoramento de Infraestrutura e Aplicação (`pingcom-debian13`):** Coleta métricas do sistema Linux, estado do serviço gerenciado pelo `systemd` (`pingcom.service`), tamanho do banco de dados local SQLite (`pingcom.db`), consumo de memória RSS do processo Node.js e métricas de status do Nginx (`stub_status`).
- **Monitoramento Externo / *Blackbox* e Autenticação JWT (`Web Scenario`):** Simula o acesso ao front-end estático, executa login via `POST /api/auth/login` com payload JSON (`Raw data`), extrai o token JWT via expressão regular na variável `{token}` e valida uma consulta autenticada em `GET /api/dashboard` com cabeçalho `Authorization: Bearer {token}`.
- **Detecção de Falhas e Preparação para Visualização:** Define *triggers* para indisponibilidade do serviço, falhas de HTTP/JWT, latência elevada e expiração de certificado TLS, além de estruturar o painel de acompanhamento em tempo real.

---

## Arquitetura e Topologia de Monitoramento

O ambiente é composto por duas máquinas virtuais: o servidor de monitoramento **Zabbix Server 7.0** rodando em **Oracle Linux 8** (`oracle.myguest.virtualbox.org`) e o host da aplicação **PING.COM** rodando em **Debian 13** (`pingcom-debian13`, ex.: `192.168.1.67`).

```text
┌─────────────────────────────────────────────┐       ┌───────────────────────────────────────────────────────┐
│        Zabbix Server 7.0 LTS (Oracle 8)     │       │         App Host: pingcom-debian13 (Debian 13)        │
│        oracle.myguest.virtualbox.org        │       │            Ex.: 192.168.1.67 / 127.0.0.1              │
├─────────────────────────────────────────────┤       ├───────────────────────────────────────────────────────┤
│ • Zabbix Server + Frontend Web (7.0)        │◄─10050│ • zabbix-agent2                                       │
│ • HTTP Pollers (StartHTTPPollers)           │──HTTP►│ • Nginx (Reverse Proxy + stub_status em :8080)        │
│ • zabbix-agent2 (ajustado conflito :10050)  │       │ • systemd: pingcom.service (Node.js / Express)        │
│                                             │       │ • SQLite local: /home/kalel/projetoPING.COM/data/     │
│                                             │       │   pingcom.db                                          │
└─────────────────────────────────────────────┘       └───────────────────────────────────────────────────────┘
```

### Resumo dos Componentes e Endpoints

| Componente / Alvo | Host | Endereço / Caminho | Finalidade no Monitoramento |
| :--- | :--- | :--- | :--- |
| **Zabbix Server & Frontend** | `oracle` (Oracle Linux 8) | Frontend Web Zabbix 7.0 | Coleta ativa/passiva, execução de Web Scenarios, triggers e dashboards |
| **Zabbix Agent 2 (App)** | `pingcom-debian13` (Debian 13) | Porta `10050/TCP` | Coleta de métricas do SO, systemd, processos e arquivos |
| **Nginx Proxy & Status** | `pingcom-debian13` | Proxy na porta `80` (e/ou `3000`); `/basic_status` em `127.0.0.1:8080` | Exposição da aplicação e métricas de status/versão do Nginx |
| **Serviço PING.COM** | `pingcom-debian13` | systemd: `pingcom.service` | Verificação de estado (`active` vs. inativo/falho) e memória do Node.js |
| **Banco SQLite** | `pingcom-debian13` | `/home/kalel/projetoPING.COM/data/pingcom.db` | Acompanhamento do tamanho do arquivo de banco de dados local |
| **API PING.COM** | `pingcom-debian13` | `/api/auth/login` e `/api/dashboard` | Autenticação JWT e consulta autenticada ao dashboard |

---

## Detalhamento dos Hosts, Serviços e Itens Monitorados

### 1. Host `pingcom-debian13` (Debian 13)
- **Templates e Itens do Sistema e Nginx:** Vinculação dos templates de agente Zabbix para Linux e Nginx, ajustando o endpoint de status (`stub_status`) na porta `8080` (`/basic_status`) e garantindo o retorno esperado no pré-processamento do cabeçalho `Server: nginx/...`.
- **Serviço `pingcom.service` (systemd):** Item monitorando o estado da unidade systemd do PING.COM (`systemd.unit.info[pingcom.service]`), configurado com tipo de informação **Text** para registrar adequadamente valores textuais como `"active"`.
- **Banco de Dados SQLite (`pingcom.db`):** Item para monitorar o tamanho em bytes do arquivo `/home/kalel/projetoPING.COM/data/pingcom.db` (`vfs.file.size[/home/kalel/projetoPING.COM/data/pingcom.db]`), com permissões de travessia (`+x`) nos diretórios pais e leitura para o usuário `zabbix`.
- **Processo Node.js:** Item para acompanhar o consumo de memória RSS do processo `node` da aplicação (`proc.mem[node,...]`).

### 2. Zabbix Server (`oracle` — Oracle Linux 8)
- **Execução do Serviço e Resolução de Conflito de Porta:** Ajuste do `zabbix-agent2` no Oracle Linux 8 após falha inicial por `bind: address already in use` na porta `10050/TCP` causada por agente antigo/conflitante ocupando a porta.
- **Execução de Web Scenarios:** Configuração de `StartHTTPPollers` em `/etc/zabbix/zabbix_server.conf` para suportar requisições HTTP/HTTPS de cenários web.

---

## Etapas Executadas e Resoluções Técnicas

Durante a implantação e validação do monitoramento, as seguintes etapas e ajustes práticos foram concluídos:

1. **Implantação da Aplicação, Proxy e Agentes (Etapas 1 a 3):** Aplicação PING.COM em execução via systemd (`pingcom.service`) atrás de proxy reverso Nginx, endpoint `stub_status` configurado na porta `8080`, `zabbix-agent2` instalado e resolução do conflito na porta `10050` no Oracle Linux 8.
2. **Cadastro do Host, Templates e Itens Customizados (Etapa 4):** Host `pingcom-debian13` criado no Zabbix com templates vinculados, itens de SQLite e Node.js configurados, e ajuste do tipo do item de estado do serviço para **Text** após erro inicial de tipo numérico ao receber `"active"`.
3. **Permissão de Acesso ao Arquivo SQLite (`pingcom.db`):** Correção do erro `Cannot obtain file information: stat /home/kalel/projetoPING.COM/data/pingcom.db: permission denied` aplicando permissão de travessia (`+x`) em `/home/kalel`, `/home/kalel/projetoPING.COM` e `/home/kalel/projetoPING.COM/data`, além de permissão de leitura ao usuário `zabbix` (`setfacl` / `chmod`).
4. **Pré-processamento do Cabeçalho `Server: nginx` no `/basic_status`:** Correção do erro de expressão regular no pré-processamento do template Nginx (`(?i)Server: nginx\/(.+(?<!\r))`) verificando a resposta com `curl -i http://127.0.0.1:8080/basic_status` e habilitando `server_tokens on;` no bloco `127.0.0.1:8080` do Nginx.
5. **Configuração do Web Scenario Autenticado por JWT e Validação Final (Etapa 5):** Criação do cenário com usuário de serviço dedicado, variáveis `{user}`, `{password}` e extração de `{token}` via regex, validação do cenário em *Monitoring → Web scenarios*, *Latest data* e *Problems*, e início da estruturação do Dashboard do PING.COM.

---

## Fluxo de Monitoramento Web com JWT (Web Scenario)

O cenário **`PING.COM - End-to-End (Front-end + API JWT)`** no host `pingcom-debian13` valida a disponibilidade funcional e autenticada em três passos sequenciais (usando `<URL_BASE>`, por exemplo `http://192.168.1.67` ou `http://192.168.1.67:3000`):

### Variáveis do Cenário
- `{user}`: conta de serviço dedicada na aplicação (ex.: `zabbix@pingcom.local`)
- `{password}`: senha da conta de serviço

### Passo 1 — `01 - Carregamento Front-end`
- **URL:** `<URL_BASE>/`
- **Required status codes:** `200`

### Passo 2 — `02 - Login API e Obtencao JWT`
- **URL:** `<URL_BASE>/api/auth/login`
- **Post type:** `Raw data`
- **Raw data:** `{"email":"{user}","password":"{password}"}`
- **Headers:** `Content-Type = application/json`
- **Variables:** `{token}=regex:"token":"([^"]+)"`
- **Required status codes:** `200`

### Passo 3 — `03 - Consulta Dashboard (SQLite + Express)`
- **URL:** `<URL_BASE>/api/dashboard`
- **Headers:** `Authorization = Bearer {token}`
- **Required string:** `devices`
- **Required status codes:** `200`

---

## Triggers e Alertas Configurados

As triggers associadas ao host `pingcom-debian13` cobrem indisponibilidade de serviço, falhas da API/JWT, degradação de tempo de resposta e vencimento TLS:

- **Serviço `pingcom.service` fora de `active`:**
  ```text
  last(/pingcom-debian13/systemd.unit.info[pingcom.service])<>"active"
  ```

- **HTTP Status diferente de 200 no Dashboard (2 falhas consecutivas):**
  ```text
```text
last(/pingcom-debian13/web.test.rspcode[PING.COM - End-to-End (Front-end + API JWT),03 - Consulta Dashboard (SQLite + Express)],#1)<>200 and last(/pingcom-debian13/web.test.rspcode[PING.COM - End-to-End (Front-end + API JWT),03 - Consulta Dashboard (SQLite + Express)],#2)<>200
```

  **Falha geral no Web Scenario:**
  ```text
  last(/pingcom-debian13/web.test.fail[PING.COM - End-to-End (Front-end + API JWT)])<>0
  ```

  **Tempo de resposta alto na API (> 1.5s em média nos últimos 5 minutos):**
  ```text
  avg(/pingcom-debian13/web.test.time[PING.COM - End-to-End (Front-end + API JWT),03 - Consulta Dashboard (SQLite + Express),resp],5m)>1.5
  ```

  **Expiração do Certificado SSL (< 7 dias, quando em HTTPS):**
  ```text
  last(/pingcom-debian13/cert.expire_in)<604800
  ```

## Guia de Validação e Testes

Utilize os comandos e telas abaixo para verificar a saúde do ambiente de ponta a ponta:

| Item / Camada | Onde Verificar / Executar | Comando ou Caminho | Comportamento Esperado |
| :--- | :--- | :--- | :--- |
| **Agente no Oracle Linux 8** | `oracle` | `sudo systemctl status zabbix-agent2 --no-pager` | Status `active (running)` sem erro na porta `10050` |
| **Acesso ao SQLite pelo Agente** | `pingcom-debian13` | `sudo -u zabbix zabbix_agent2 -t 'vfs.file.size[/home/kalel/projetoPING.COM/data/pingcom.db]'` | Retorna `[u|<tamanho_em_bytes>]` sem `permission denied` |
| **Endpoint stub_status e Cabeçalho** | `pingcom-debian13` | `curl -i http://127.0.0.1:8080/basic_status` | Retorna `HTTP/1.1 200 OK`, dados do `stub_status` e cabeçalho `Server: nginx/...` |
| **Endpoint de Login JWT** | `oracle` | `curl -i -X POST http://192.168.1.67/api/auth/login -H "Content-Type: application/json" -d '{"email":"zabbix@pingcom.local","password":"..."}'` | Retorna resposta HTTP da API (ex.: `200 OK` com token) |
| **Disponibilidade e Coleta** | Frontend Zabbix | `Monitoring → Hosts`, `Latest data` e `Web scenarios` (`pingcom-debian13`) | `ZBX` e `Web` ativos, últimos valores recentes e 3 passos concluindo sem erro |
| **Problemas Ativos** | Frontend Zabbix | `Monitoring → Problems` (`pingcom-debian13`) | Sem alertas ativos quando o sistema e a API estão saudáveis |

## Comandos Úteis de Diagnóstico e Operação

```bash
# Validar sintaxe da configuração do Zabbix Agent 2 e ver logs recentes
sudo zabbix_agent2 -T -c /etc/zabbix/zabbix_agent2.conf
sudo journalctl -u zabbix-agent2 -n 20 --no-pager

# Verificar uso da porta 10050 no Oracle Linux 8
sudo ss -tulpn | grep 10050

# Testar permissão do usuário zabbix no arquivo SQLite no Debian 13
sudo -u zabbix stat /home/kalel/projetoPING.COM/data/pingcom.db
sudo -u zabbix zabbix_agent2 -t 'vfs.file.size[/home/kalel/projetoPING.COM/data/pingcom.db]'

# Validar configuração do Nginx e recarregar após alterar server_tokens / stub_status
sudo nginx -t && sudo systemctl reload nginx
curl -i http://127.0.0.1:8080/basic_status
```
