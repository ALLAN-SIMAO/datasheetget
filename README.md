# Datasheet Get – Gerador de Datasheets a partir de links de produto

API em Python (Flask) que recebe o link de um produto, faz o scraping da página e gera o **datasheet em Word (.docx) e PDF** no padrão Ventura (cabeçalho da empresa, título, foto, descrição e ficha técnica). Ao terminar, envia o resultado para um **webhook** (normalmente o bot de WhatsApp).

## Como funciona

1. O cliente faz `POST /api/datasheet/processar` com a URL do produto.
2. A API responde na hora (`202`) com um `request_id` e processa em segundo plano.
3. O `ScraperManager` identifica o site pelo domínio (`config.py`) e carrega o scraper correspondente em `scrapers/`.
   - Site sem scraper próprio → usa o **`UniversalScraper`** (JSON-LD, tabelas de especificação etc.), se `UNIVERSAL_ATIVO = True`.
4. `utils/generator.py` gera os arquivos `.docx` e `.pdf` na pasta de saída.
5. O resultado (links de download ou erro) é enviado ao `webhook_url`.
6. Falhas que parecem bug podem abrir uma **issue automática** neste repositório (opcional).

## Estrutura

```
api.py               # API principal (porta 6004)
run.py               # Versão "monolito" da API, usada para gerar o executável (run.spec)
scraper_manager.py   # Escolhe e executa o scraper certo para cada URL
config.py            # Sites suportados (domínio → módulo/classe) e sites bloqueados
scrapers/            # Um scraper por site + base.py + universal.py
utils/
  generator.py       # Geração de Word e PDF
  logger.py          # Logs (pasta de rede + logs/ local)
  seguranca.py       # Validação de URL, webhook e token da API
  issues.py          # Abertura automática de issues no GitHub
  ventura.png        # Logo usado no cabeçalho
tests/               # Testes (unittest) com fixtures HTML
run.spec             # Configuração do PyInstaller
```

## Sites suportados

Há scrapers dedicados para mais de 60 lojas e fabricantes, entre eles: Mercado Livre, Amazon, Kabum, Pichau, Terabyte, Magalu / Magalu Empresas, Fast Shop, Casas Bahia, Leroy Merlin, Madeira Madeira, Kalunga, Dell, Lenovo, Samsung, Epson, Intelbras, WEG, Eaton, Elgin, Brastemp, Consul, Electrolux, Midea, Frigelar, Dufrio, Ingram Micro, Agis, Oderco, Fujioka, Tambasa, B&H Photo, Brady, Vonder, entre outros.

A lista completa fica em `SITES_CONFIG`, no `config.py`. Qualquer outro link cai no scraper universal.

### Adicionar um site novo

1. Crie `scrapers/<site>.py` com uma classe herdando de `BaseScraper` e implementando `executar()`.
2. Registre em `SITES_CONFIG` (`config.py`):

```python
'MEUSITE': {
    'padroes_url': [r'meusite\.com\.br'],
    'modulo': 'meusite',
    'classe': 'MeuSiteScraper'
},
```

Para desativar temporariamente um domínio, adicione-o em `SITES_BLOQUEADOS`.

## Requisitos

- Python 3.13 (ambiente atual: Windows Server 2012 R2)
- Google Chrome 109 (usado pelo `undetected-chromedriver` nos sites que exigem navegador)
- Acesso às pastas de rede de saída e de log (ver abaixo)

## Instalação

```bash
pip install -r requirements.txt
pip install fpdf2   # ou fpdf, conforme instalado no servidor
```

## Configuração

Os caminhos estão definidos no código:

| Onde | O quê | Valor atual |
|---|---|---|
| `api.py` → `CAMINHO_PERSONALIZADO` | Pasta onde os datasheets são salvos (vazio = `output/`) | `\\SERVIDOR2\Publico\Datasheet` |
| `utils/logger.py` → `LOG_DIR_SERVIDOR` | Pasta do log em tempo real (cópia local em `logs/`) | `\\SERVIDOR2\Publico\ALLAN\Logs` |
| `utils/generator.py` → `LOGO_PATH` | Logo do cabeçalho | `utils/ventura.png` |
| `api.py` → `URL_CALLBACK_API_NOVA` | Webhook padrão quando nenhum é informado | `http://127.0.0.1:3000/api/datasheet/webhook` |

Variáveis de ambiente opcionais:

| Variável | Descrição |
|---|---|
| `DATASHEET_API_TOKEN` | Se definida, exige o token no cabeçalho `X-Api-Token` ou `Authorization: Bearer <token>` |
| `DATASHEET_WEBHOOK_HOSTS` | Hosts aceitos como webhook, separados por vírgula (ex.: `127.0.0.1,localhost`). Vazio = qualquer um |
| `GITHUB_TOKEN_ISSUES` | Ativa a abertura automática de issues (máx. 5 novas por dia) |
| `ANTHROPIC_API_KEY` | Usada para incluir na issue uma explicação do erro gerada por IA |

## Uso

```bash
python api.py
```

A API sobe em `http://0.0.0.0:6004`.

### Endpoints

| Método | Rota | Descrição |
|---|---|---|
| `POST` | `/api/datasheet/processar` | Inicia a geração de um ou mais datasheets |
| `GET` | `/api/status/<request_id>` | Consulta o andamento / resultado |
| `GET` | `/download/<arquivo>` | Baixa um arquivo gerado |
| `GET` | `/health` | Status da API, pasta de saída, log e pedidos ativos |

### Exemplos de requisição

Formato simples (um ou vários links):

```json
{ "url": "https://www.kabum.com.br/produto/...", "webhook_url": "http://127.0.0.1:3000/api/datasheet/webhook", "custom_id": "abc123" }
```

```json
{ "urls": ["https://...", "https://..."] }
```

Formato do gateway (bot):

```json
{ "codigoTarefa": "uuid", "dados": { "url": "https://...", "webhook_url": "http://IP:5000/api/datasheet/webhook" } }
```

Teste rápido no PowerShell:

```powershell
Invoke-RestMethod -Uri "http://localhost:6004/api/datasheet/processar" -Method Post -ContentType "application/json" -Body '{"url":"LINK DO PRODUTO"}'
```

### Retorno no webhook

```json
{
  "status": "CONCLUIDO",
  "sucesso": true,
  "request_id": "abc123",
  "codigoTarefa": "uuid",
  "download": { "pdf": "http://.../download/arquivo.pdf", "word": "http://.../download/arquivo.docx" }
}
```

Em caso de falha: `"status": "ERRO"`, `"sucesso": false` e o campo `"erro"` com a mensagem.

## Testes

```bash
python -m unittest discover tests
```

## Gerar executável

```bash
pyinstaller run.spec
```
