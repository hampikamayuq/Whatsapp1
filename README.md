# QARA Lead Analyzer — Kommo + WhatsApp

Ferramenta em Python para analisar leads e conversas vindas do **Kommo** ou do **WhatsApp** e gerar relatórios de prioridade de follow-up comercial para a Clínica QARA.

A ferramenta identifica automaticamente origem/canal, especialidade, cidade/unidade, etapa do funil, tipo de pagamento, paciente de retorno, urgência, objeções, sentimento negativo, tempo de resposta e leads que precisam de ação imediata.

Não usa dependências externas: basta Python 3.10+.

## Fontes suportadas

| Fonte | Como usar | Melhor para | Observações |
| --- | --- | --- | --- |
| Export WhatsApp `.txt` | `--whatsapp-export chat.txt` | Histórico simples e validação rápida | Também aceita pasta com vários `.txt` e `.zip` com exports. |
| Banco WhatsApp `msgstore.db` | `--msgstore-db msgstore.db` (ou `--whatsapp-db msgstore.db`) | Histórico local já descriptografado | `msgstore.db.crypt14`/`crypt15` não é descriptografado diretamente. |
| Arquivos Kommo JSON/CSV | `--leads-file ... --messages-file ...` | Exports manuais do Kommo ou dados normalizados | Útil também para dados vindos de webhook WhatsApp já convertidos. |
| API Kommo | `--from-api` | Rotina automática com Kommo | Usa `KOMMO_SUBDOMAIN` e `KOMMO_ACCESS_TOKEN`. |
| Relatório JSON salvo | `--from-report analise.json` | Re-renderizar sem buscar dados de novo | Gera Markdown, HTML ou CSV a partir de um JSON anterior. |

## Saídas suportadas

- `markdown` — relatório legível em `.md`.
- `html` — relatório interativo com gráficos Chart.js.
- `json` — relatório completo estruturado para reuso.
- `csv` — tabela de prioridades.

## Uso rápido com WhatsApp

### 1. Export do WhatsApp (`.txt`, pasta ou `.zip`)

```bash
python3 kommo_lead_analyzer.py \
  --whatsapp-export examples/whatsapp_chat.txt \
  --business-name "Clínica QARA" \
  --format html \
  --output relatorio_whatsapp.html
```

Para uma pasta com vários exports:

```bash
python3 kommo_lead_analyzer.py \
  --whatsapp-export exports_whatsapp/ \
  --business-name "Clínica QARA" \
  --output relatorio_whatsapp.md
```

Use `--business-name` para informar o nome que aparece nas mensagens enviadas pela clínica. Tudo que não bater com esse nome é tratado como mensagem recebida do paciente/lead. O argumento pode ser repetido:

```bash
python3 kommo_lead_analyzer.py \
  --whatsapp-export exports_whatsapp/ \
  --business-name "Clínica QARA" \
  --business-name "QARA"
```

Se o export estiver no formato americano mês/dia/ano, use:

```bash
--whatsapp-date-order mdy
```

### 2. Banco WhatsApp `msgstore.db`

A ferramenta lê um `msgstore.db` **já descriptografado** em formato SQLite:

```bash
python3 kommo_lead_analyzer.py \
  --msgstore-db caminho/para/msgstore.db \
  --format html \
  --output relatorio_whatsapp_db.html
```

Arquivos como `msgstore.db.crypt14`/`crypt15` são backups criptografados. O analisador **não** descriptografa esses arquivos diretamente. Para usar esse histórico, restaure o backup no WhatsApp e exporte as conversas, ou forneça um `msgstore.db` já descriptografado.

### 3. QR Code / integração contínua

Há dois caminhos diferentes:

1. **QR oficial de coexistência/ativação da Meta** — recomendado para produção. Depois da autorização, as mensagens chegam por webhooks/API do WhatsApp Business Platform ou por um provedor oficial.
2. **QR do WhatsApp Web não oficial** — não recomendado para produção, porque pode quebrar, cair sessão ou violar políticas/segurança.

O fluxo recomendado é usar QR oficial/coexistência para conectar o número, gravar mensagens recebidas por webhook em JSON/CSV ou banco, e então rodar o analisador sobre esses dados normalizados.

Mais detalhes:

- [`docs/whatsapp_options_report.md`](docs/whatsapp_options_report.md) — opções de integração WhatsApp e trade-offs.
- [`docs/whatsapp_backup_qr.md`](docs/whatsapp_backup_qr.md) — `msgstore.db.crypt14`, `msgstore.db` e QR Code.

## Uso com arquivos exportados do Kommo ou dados normalizados

```bash
python3 kommo_lead_analyzer.py \
  --leads-file examples/leads.json \
  --messages-file examples/messages.json \
  --output kommo_analysis.md
```

Gerar HTML interativo:

```bash
python3 kommo_lead_analyzer.py \
  --leads-file examples/leads.json \
  --messages-file examples/messages.json \
  --format html \
  --output relatorio.html
```

Gerar CSV:

```bash
python3 kommo_lead_analyzer.py \
  --leads-file examples/leads.json \
  --messages-file examples/messages.json \
  --format csv \
  --output priorities.csv
```

## Uso com API do Kommo

```bash
export KOMMO_SUBDOMAIN="sua-conta"
export KOMMO_ACCESS_TOKEN="seu-token-oauth"

# Opcional: necessário para ler histórico completo dos Talks via Chats API.
export KOMMO_CHAT_SCOPE_ID="scope-id-do-canal"
export KOMMO_CHAT_SECRET="secret-do-canal"

python3 kommo_lead_analyzer.py \
  --from-api \
  --stale-hours 48 \
  --top-n 30 \
  --output kommo_analysis.md
```

O `KOMMO_ACCESS_TOKEN` permite buscar leads, notas e a lista de Talks pela API v4. Para ler o histórico de mensagens de cada Talk, a Kommo usa a **Chats API** (`amojo.kommo.com`), que exige assinatura com `scope_id` e `secret` do canal. Se `KOMMO_CHAT_SCOPE_ID` e `KOMMO_CHAT_SECRET` não estiverem configurados, a ferramenta pula as mensagens de Talks e mostra um aviso no log.

Gerar HTML a partir da API:

```bash
python3 kommo_lead_analyzer.py \
  --from-api \
  --format html \
  --output relatorio.html
```

Re-renderizar sem chamar a API novamente:

```bash
# Gera o JSON uma vez
python3 kommo_lead_analyzer.py --from-api --format json --output analise.json

# Re-renderiza em HTML e Markdown sem nova chamada à API
python3 kommo_lead_analyzer.py --from-report analise.json --format html --output relatorio.html
python3 kommo_lead_analyzer.py --from-report analise.json --format markdown --output relatorio.md
```

Filtrar por período:

```bash
python3 kommo_lead_analyzer.py \
  --from-api \
  --filter-from 2026-05-01 \
  --filter-to 2026-05-31 \
  --output maio.md
```

## O que a ferramenta detecta

- **Canal de captação** — Instagram, anúncio pago, site/página, indicação direta.
- **Especialidade solicitada** — unhas (Dr. Miguel), cabelo (Dra. Diana), cirurgia (Dr. Diego), psoríase/dermatite/hidradenite (Dra. Manuela), dermatopediatria, estética, pele geral.
- **Cidade preferida** — Copacabana, Barra da Tijuca, São Paulo.
- **Etapa do funil do bot** — sem interação, boas-vindas, perfil do médico, cidade, agendamento ou fallback para equipe.
- **Tipo de pagamento** — convênio ou particular quando mencionado.
- **Paciente de retorno** — quando a conversa indica retorno/remarcação/paciente antigo.
- **Sinais comerciais** — intenção de compra, objeções, urgência e sentimento negativo.
- **SLA comercial** — leads sem resposta, leads vencidos e tempo de primeira resposta.

## Relatório gerado

O relatório inclui:

1. **Visão Geral** — totais, leads sem resposta, tempo médio de resposta e primeira resposta.
2. **Canal de Captação** — distribuição por origem com percentual.
3. **Por Especialidade** — leads, quantos agendaram e taxa de conversão por especialidade.
4. **Por Unidade** — distribuição por cidade.
5. **Funil do Bot** — quantos leads chegaram a cada etapa.
6. **Tipo de Pagamento** — convênio vs. particular quando mencionado.
7. **Distribuição Temporal** — leads por hora UTC e por dia da semana.
8. **⚠️ Urgente** — leads vencidos sem resposta.
9. **🔔 Tarefa Vencida** — leads com tarefa atrasada no Kommo, quando disponível.
10. **📬 Aguardando Resposta** — leads sem resposta ainda dentro do prazo.
11. **Top Prioridades** — tabela com ID, canal, especialidade, cidade, etapa, score e recomendação.

O HTML usa Chart.js com gráficos interativos de rosca, barras horizontais e barras verticais. O ID do lead/conversa aparece em destaque nas tabelas.

## Argumentos disponíveis

| Argumento | Padrão | Descrição |
| --- | --- | --- |
| `--leads-file` | — | Arquivo JSON/CSV com leads exportados. Mutuamente exclusivo com `--from-api`, `--whatsapp-export` e `--msgstore-db`/`--whatsapp-db`. |
| `--from-api` | — | Busca leads e notas pela API do Kommo. |
| `--from-report` | — | Lê um relatório JSON gerado anteriormente e re-renderiza sem chamar a API. |
| `--messages-file` | — | Arquivo JSON/CSV com mensagens/notas. Obrigatório com `--leads-file`. |
| `--whatsapp-export` | — | Arquivo `.txt`, pasta ou `.zip` com conversas exportadas do WhatsApp. |
| `--msgstore-db` / `--whatsapp-db` | — | Arquivo `msgstore.db` descriptografado do WhatsApp em formato SQLite. `msgstore.db.crypt14` não é descriptografado diretamente. |
| `--business-name` | `Clínica QARA/QARA/Você` | Nome que identifica mensagens enviadas pela clínica nos exports do WhatsApp. Pode repetir o argumento. |
| `--whatsapp-date-order` | `dmy` | Ordem de data dos exports: `dmy` para Brasil/Europa ou `mdy` para EUA. |
| `--output` | `kommo_analysis.md` | Caminho do arquivo de saída. |
| `--format` | `markdown` | Formato: `markdown`, `html`, `json` ou `csv`. |
| `--stale-hours` | `48` | Horas sem resposta para considerar o lead vencido. |
| `--top-n` | `30` | Número de leads exibidos nas tabelas do relatório. |
| `--filter-from` | — | Data ISO 8601 de início do filtro. Só com `--from-api`. Ex.: `2026-01-01`. |
| `--filter-to` | — | Data ISO 8601 de fim do filtro. Só com `--from-api`. Ex.: `2026-12-31`. |
| `--no-delta` | — | Desativa o relatório delta, sem ler nem salvar snapshot anterior. |
| `--probe` | — | Modo diagnóstico: inspeciona endpoints da API para 1 lead. Requer `--from-api` e não gera relatório. |

## Campos aceitos em JSON/CSV

A ferramenta reconhece nomes comuns de campos para compatibilidade com diferentes exports:

- **Leads:** `id`, `lead_id`, `entity_id`, `name`, `status_id`, `pipeline_id`, `price`, `created_at`.
- **Mensagens/notas:** `lead_id`, `entity_id`, `parent_id`, `text`, `message`, `body`, `comment`, `note`, `created_at`, `direction`, `sender_type`, `note_type`.

A direção da mensagem é detectada por campo `direction`/`sender_type`, `note_type` inteiro do Kommo (4=chamada entrada, 10=chamada saída, 25=SMS entrada, 26=SMS saída, 102/103=mensagens), ou prefixo no texto (`Cliente:`, `Vendedor:`).

Para dados vindos de webhook WhatsApp/Cloud API, normalize cada mensagem para pelo menos:

```json
{
  "lead_id": "telefone-ou-id-da-conversa",
  "text": "mensagem do paciente ou da clínica",
  "created_at": "2026-05-17T12:00:00Z",
  "direction": "incoming"
}
```

## Rodar automaticamente com GitHub Actions

O workflow `.github/workflows/kommo-analysis.yml` executa a análise da API do Kommo manualmente ou todos os dias às 12:00 UTC.

Configure estes secrets em **Settings → Secrets and variables → Actions**:

| Secret | Obrigatório | Descrição |
| --- | --- | --- |
| `KOMMO_SUBDOMAIN` | ✅ | Subdomínio da conta, sem `https://` e sem `.kommo.com`. |
| `KOMMO_ACCESS_TOKEN` | ✅ | Token de acesso ativo da integração Kommo. |
| `KOMMO_CHAT_SCOPE_ID` | — | Scope ID do canal da Chats API para ler histórico de Talks via WhatsApp. |
| `KOMMO_CHAT_SECRET` | — | Secret do canal da Chats API, par com `KOMMO_CHAT_SCOPE_ID`. |
| `SLACK_WEBHOOK_URL` | — | URL do Incoming Webhook do Slack para notificação automática ao final. |

Após configurar, abra a aba **Actions**, selecione **Kommo Lead Analysis** e clique em **Run workflow**.

O workflow:

1. Chama a API do Kommo uma única vez e salva o JSON.
2. Re-renderiza Markdown e HTML a partir do JSON sem nova chamada à API.
3. Envia notificação no Slack se `SLACK_WEBHOOK_URL` estiver configurado.
4. Disponibiliza dois artifacts: `kommo-analysis-markdown` e `kommo-analysis-html`.

> **Segurança:** nunca coloque tokens, backups, `msgstore.db`, exports de conversas ou dados de pacientes no código, no README, em exemplos reais ou em commits. Se um token foi compartilhado em chat ou commit, revogue no Kommo e gere outro antes de salvar nos secrets do GitHub.

## Exemplo de relatório

```markdown
# Análise de Leads — Clínica QARA
_Gerado em 2026-05-15T12:00:00Z_

## Canal de Captação
| Canal            | Leads | %   |
| Instagram        | 43    | 30% |
| Anúncio          | 38    | 27% |
| Site/Página      | 35    | 24% |
| Direto/Indicação | 27    | 19% |

## Por Especialidade
| Especialidade          | Leads | Agendou | Conv. % |
| Unhas (Dr. Miguel)     | 52    | 31      | 60%     |
| Cabelo (Dra. Diana)    | 28    | 18      | 64%     |
| Cirurgia (Dr. Diego)   | 27    | 18      | 67%     |

## ⚠️ Urgente — Sem Resposta Vencida
| ID       | Lead        | Especialidade      | Cidade     | Sem resp. |
| `123456` | Maria Silva | Unhas (Dr. Miguel) | Copacabana | 72.3h     |

## Top Prioridades
| ID       | Lead     | Canal     | Especialidade      | Cidade     | Etapa Bot              | Msgs | Sem resp. | Score | Recomendação |
| `123456` | Maria... | Instagram | Unhas (Dr. Miguel) | Copacabana | Chegou ao agendamento  | 5    | 72.3h ⚠️  | 85    | Responder agora... |
```
