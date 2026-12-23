# Simulador de custos de sustentação de workflows

Quanto custa reduzir o prazo de atendimento de um workflow de 8 para 4 horas? O simulador estima o custo mensal de suporte, detalha o peso de cada fator e salva os cenários para comparação. Você pode usar a interface web ou integrar a simulação a outro sistema pela API REST.

**[Execução local](#execução-local) · [Exemplo](#exemplo-de-simulação) · [Cálculo](#como-o-custo-é-calculado) · [API](#api-rest) · [Arquitetura](#arquitetura) · [Testes](#testes)**

## Comparação de cenários

Considere **3 workflows de produto**, cada um executado duas vezes por dia, com 95% de assertividade. Mantendo os demais parâmetros do [exemplo](#exemplo-de-simulação), variar apenas o prazo de atendimento (SLA) produz estes resultados.

| SLA | Custo mensal por workflow | Total mensal para 3 workflows | Diferença em relação a 8h |
|:---|---:|---:|---:|
| 8h | R$ 164,95 | R$ 494,85 | — |
| **4h** | **R$ 260,92** | **R$ 782,76** | **+ R$ 287,91** |
| 2h | R$ 324,90 | R$ 974,70 | + R$ 479,85 |

O SLA altera tanto a base de cálculo quanto os adicionais de frequência e complexidade. Já o adicional por falhas permanece em R$ 5,00 por workflow nos três cenários.

> [!NOTE]
> Os valores e pesos são fictícios e servem para demonstração. A estimativa cobre a sustentação dos workflows. Gastos com infraestrutura em nuvem ficam fora do cálculo.

## Execução local

Com Git, Docker e Docker Compose instalados, inicie o Docker e verifique se as portas `8080` e `8000` estão livres.

```bash
git clone https://github.com/danieldsc123/Simulador-de-custos-de-workflows.git
cd Simulador-de-custos-de-workflows
docker compose up --build -d
```

| Acesso | Finalidade |
|---|---|
| [Simulador](http://localhost:8080) | Preencher o formulário, comparar resultados e exportar o CSV |
| [Swagger UI](http://localhost:8000/docs) | Consultar os campos aceitos e testar as rotas |
| [Saúde da API](http://localhost:8000/health) | Confirmar que a API responde com `{"status":"ok"}` |

Se a interface abrir sem carregar os dados, consulte `docker compose logs backend`. Abra a página pela porta `8080` para que o Nginx encaminhe as chamadas da interface à API.

Para encerrar, execute `docker compose down` na raiz do projeto. O histórico permanece em `backend/data/workflows.db` na máquina local.

## Exemplo de simulação

1. Abra o [simulador](http://localhost:8080) e selecione **Produto**, **3 workflows**, frequência **Diária** e **2 execuções diárias**.
2. Escolha complexidade **Média** para o processo e **Baixa** para a validação.
3. Defina o SLA em **4h**, selecione **Sem plantão**, mantenha a cobertura em **horário comercial** e informe **95%** de assertividade.
4. Clique em **Adicionar e Calcular Workflow**. A coluna **Custo Mensal** deve exibir **R$ 782,76**.
5. Para comparar outro SLA, preencha novamente a quantidade de workflows e as execuções diárias. Esses campos voltam a 1 após cada cálculo.

A interface carrega as 50 simulações mais recentes ao abrir. **Exportar Google Planilhas (.csv)** baixa as linhas exibidas na tabela em um arquivo separado por ponto e vírgula. Para remover uma simulação do histórico, clique em **Excluir** e confirme.

> O campo **Nome do processo** aparece no formulário, mas a API atual não o salva. Na tabela e no CSV, o nome aparece como `—`.

## Como o custo é calculado

A [calculadora](backend/app/services/calculator.py) aplica o multiplicador do SLA ao valor da camada. Cada adicional percentual incide sobre essa mesma base ajustada. A quantidade de workflows entra apenas no final.

| Etapa | Cálculo para o cenário de 4h | Valor |
|---|---|---:|
| Base com SLA | R$ 70,00 da camada produto × 1,6 | R$ 112,00 |
| Frequência | (60 execuções − 1 incluída) × 1,5% de R$ 112,00 | R$ 99,12 |
| Complexidade do processo | 20% da base | R$ 22,40 |
| Complexidade da validação | 20% da base | R$ 22,40 |
| Plantão e cobertura | Sem plantão, em horário comercial | R$ 0,00 |
| **Subtotal por workflow** (`custo_retainer`) | Base ajustada + adicionais operacionais | **R$ 255,92** |
| Falhas estimadas | (100% − 95%) × R$ 100,00 por chamado | R$ 5,00 |
| **Custo mensal total** | **(R$ 255,92 + R$ 5,00) × 3** | **R$ 782,76** |

O modelo considera 30 dias para a frequência diária, 4 execuções para a semanal e 1 para a mensal. A primeira execução está incluída na base. O adicional por falhas é calculado uma vez por workflow, independentemente do número de execuções.

<details>
<summary><strong>Consultar os parâmetros e pesos do modelo</strong></summary>

| Campo da API | Valores e efeitos |
|---|---|
| `layer` | `plataforma` R$ 50 · `produto` R$ 70 · `ModelosAA` R$ 90 |
| `sla` | `8h` × 1,0 · `6h` × 1,3 · `4h` × 1,6 · `2h` × 2,0 |
| `on_call_type` | `Sem plantão` 0% · `Com plantão` +50% |
| `coverage` | `8 x 5` 0% · `5 x 12` +80% |
| `frequency_days` | `1` diária · `7` semanal · `30` mensal |
| `daily_execution_count` | Inteiro a partir de 1. Padrão 1. Só afeta a frequência diária. |
| `process_complexity` | `Baixa` 0% · `Média` +20% · `Alta` +40% |
| `validation_complexity` | `Sem validação` 0% · `Baixa` +20% · `Média` +40% · `Alta` +70% |
| `workflow_quantity` | Inteiro a partir de 1. Multiplica o custo unitário. |
| `assertividade` | Percentual de sucesso de 1 a 100. A taxa de falha é o complemento desse percentual. |

Os pesos ficam em [pricing_config.py](backend/app/config/pricing_config.py) e as regras de entrada em [workflow.py](backend/app/models/workflow.py). Após alterar os pesos, execute `docker compose up --build -d backend`. Os registros anteriores preservam os resultados originais.

</details>

## API REST

Use a base `http://localhost:8000` para chamadas diretas. No [Swagger UI](http://localhost:8000/docs), abra `POST /workflows/simulate`, clique em **Try it out**, cole o JSON abaixo e escolha **Execute**.

```json
{
  "layer": "produto",
  "sla": "4h",
  "on_call_type": "Sem plantão",
  "coverage": "8 x 5",
  "frequency_days": 1,
  "daily_execution_count": 2,
  "process_complexity": "Média",
  "validation_complexity": "Baixa",
  "workflow_quantity": 3,
  "assertividade": 95
}
```

A resposta inclui `id`, `created_at`, os parâmetros validados em `input` e a composição do custo em `result`. Para o exemplo, `result.execucoes_por_mes` vale `60` e `result.custo_total` vale `782.76`. Cada requisição válida cria um registro, mesmo que os parâmetros se repitam.

| Método | Rota | Comportamento |
|---|---|---|
| `POST` | `/workflows/simulate` | Calcula e salva a simulação. Dados inválidos retornam `422`. |
| `GET` | `/workflows/history?limit=20` | Lista os registros mais recentes primeiro. O limite padrão é 20. Valores fora da faixa de 1 a 200 são ajustados ao extremo mais próximo. |
| `DELETE` | `/workflows/{sim_id}` | Exclui pelo ID retornado na criação. Se ele não existir, retorna `404`. |
| `GET` | `/health` | Verifica a disponibilidade da API. |
| `GET` | `/workflows/ping` | Verifica o roteador de workflows. |

## Arquitetura

O [Docker Compose](docker-compose.yml) inicia dois serviços. O Nginx serve a interface em HTML, CSS e JavaScript. O backend em Python 3.12 usa FastAPI, Pydantic e SQLite.

```mermaid
flowchart TD
    A["Interface web"] -->|"Requisição /api/"| B["Nginx · porta 8080"]
    B -->|"Remove o prefixo /api"| C["FastAPI · porta 8000"]
    C -->|"Parâmetros validados"| D["Calculadora de custos"]
    D -->|"Composição do custo"| C
    C -->|"Grava e consulta simulações"| E[("SQLite")]
    A -->|"Exportação local"| F["Arquivo CSV"]
```

- A [interface](frontend/js/app.js) envia o formulário e gera o CSV no navegador. O [Nginx](frontend/nginx.conf) encaminha as requisições ao backend.
- As [rotas](backend/app/routes/workflows.py) ligam a validação à calculadora. A função de cálculo recebe os parâmetros e devolve os valores sem acessar o banco.
- A [camada de persistência](backend/app/database/db.py) grava a entrada e o resultado em JSON na tabela `simulations`, junto com o ID e a data de criação em UTC.

## Testes

Os [testes da API](backend/app/tests/test_api.py) verificam a disponibilidade do serviço, a criação de uma simulação com custo positivo e a consulta do histórico. Para executá-los, use Python 3.12 em um ambiente virtual ativo e comece na raiz do projeto. O Pytest e o HTTPX são dependências de teste e precisam ser instalados à parte.

```bash
cd backend
python -m pip install -r requirements.txt pytest httpx
```

O teste de criação grava no banco. Para preservar o histórico local, execute o comando abaixo dentro de `backend`. Ele cria a tabela em um diretório temporário antes de iniciar o Pytest.

```bash
python -c "
from pathlib import Path
from tempfile import TemporaryDirectory
import gc
import pytest
from app.database import db

with TemporaryDirectory() as tmp:
    db.DB_PATH = Path(tmp) / 'test.db'
    db.init_db()
    status = pytest.main(['-q'])
    gc.collect()
raise SystemExit(status)
"
```

## Próximos passos

- Criar um painel para comparar os custos por camada e SLA.
- Explorar a integração com o Databricks.
- Preparar a aplicação para implantação em nuvem.
