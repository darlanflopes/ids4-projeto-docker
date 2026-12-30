## Ambiente de desenvolvimento

Pré-requisitos:

- **Git**
- **Docker** (ou **Docker Desktop** no Windows) com **Compose v2** recente
- **`make`** (Linux, macOS, WSL2 ou Git Bash com `make`) — opcional, há comandos diretos abaixo para quem não tem `make`.

> **Windows — erro `WSL not installed` no Docker Desktop:**
> Se ao abrir o Docker Desktop aparecer o aviso **"Windows Subsystem for Linux (WSL) is not installed"**, abra o **PowerShell como Administrador** e execute:
> ```powershell
> wsl --install
> ```
> Aguarde o download e a instalação concluírem, **reinicie o computador** e abra o Docker Desktop novamente até o status ficar *Engine running*.
>
> **Nota (erro `Wsl/UpdatePackage/HTTP_E_STATUS_FORBIDDEN` / `Proibido (403)`):**
> Se aparecer esse erro ao final da instalação do WSL, mas com a mensagem **`A operação foi concluída com êxito`**, pode ignorá-lo: o WSL já foi instalado e apenas a checagem automática de atualização foi bloqueada/limitada. Basta pressionar qualquer tecla para fechar a janela e reiniciar o computador. Caso queira atualizar depois, execute no PowerShell como Administrador:
> ```powershell
> wsl --update --web-download
> ```

---

1. Clonar o repositório
```Bash
git clone https://github.com/emersonsousa0/pet-ids.git
```
Em seguida acesse a pasta do projeto via Git Bash
```Bash
cd pet-ids
```
Exemplo:
```Bash
cd Documents/pet-ids
```
2. Subir o sistema

Com make (Linux, macOS, WSL2 ou Git Bash com make):
```Bash
make up
```

Sem make (Windows PowerShell ou Git Bash):
```Bash
git config core.hooksPath .githooks
docker compose up -d --wait
```
Nota (Git Bash no Windows): prefixe comandos com MSYS_NO_PATHCONV=1 ao passar caminhos POSIX de contêiner (ex.: PCAP_PATH=/captures/arquivo.pcap).

3. Verificar se está tudo saudável
```Bash
docker compose ps
docker compose exec redis redis-cli ping
```
Para conferir, `docker compose ps` deve mostrar (Redis, Postgres, ids-sensor, grafana, capture e inference ) como `healthy` e o Redis responde PONG.

4. Comandos úteis do dia a dia e variáveis locais

| Ação | Com `make` | Sem `make` (`docker compose`) |
| :--- | :--- | :--- |
| Subir a stack | `make up` | `docker compose up -d --wait` |
| Parar os contêineres | `make down` | `docker compose down` |
| Parar e apagar volumes/dados locais | `make reset` | `docker compose down -v` |
| Acompanhar logs | `make logs` | `docker compose logs -f` |
| Rodar lint (Ruff) | `make lint` | `docker compose run --rm -T tools check .` |

Os valores padrão (usuário, senha e portas) ficam no `docker-compose.yml`. Para alterá-los, copie `.env.example` para `.env`.

Hook de pre-commit:

O hook executa o Ruff dentro de um contêiner e exige o Docker em execução. Para corrigir apontamentos automaticamente:
```Bash
docker compose run --rm tools check --fix .
docker compose run --rm tools format .
``` 
5. Serviços de captura e análise sob demanda

### Captura para Redis Streams (IDS 16)

Suporta os modos CAPTURE_MODE=pcap e CAPTURE_MODE=live, publicando eventos no stream ids:flows. Detalhes completos em services/capture/README.md.

```Bash
# Modo replay de PCAP (no Git Bash/Windows, use MSYS_NO_PATHCONV=1)
MSYS_NO_PATHCONV=1 PCAP_PATH=/captures/teste_ids16.pcap docker compose run --rm capture

# Modo captura ao vivo
MSYS_NO_PATHCONV=1 CAPTURE_MODE=live IFACE=eth0 docker compose up -d capture

# Verificar registros publicados no stream
docker compose exec redis redis-cli XLEN ids:flows
docker compose exec redis redis-cli XREVRANGE ids:flows + - COUNT 5
```

### Suricata com regras ET Open (IDS 14)

O Suricata 8.0.3 roda em contêiner sob demanda (perfil `suricata`, fora do `make up`), lê um PCAP de `data/pcap/` e grava `eve.json`, alertas e o relatório de cobertura do ranking 80/20 em `data/suricata/<nome-do-pcap>/`.

```bash
make suricata-regras                        # instala o ET Open e grava a versão usada
make suricata-pcap PCAP=meu_arquivo.pcap    # processa data/pcap/meu_arquivo.pcap
make suricata-demo                          # gera um PCAP sintético e processa
```

Detalhes e comandos para PowerShell em `services/suricata/README.md`. Resultado da primeira execução em `docs/experimentos/ids-14-suricata-cobertura.md`.
