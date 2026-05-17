# WhatsApp — Backup `msgstore.db.crypt14` e integração por QR Code

## `msgstore.db.crypt14`

O arquivo `msgstore.db.crypt14` é um backup criptografado do WhatsApp. Ele não é um banco SQLite legível diretamente. A ferramenta agora aceita `--msgstore-db` e `--whatsapp-db`, mas esse argumento espera um `msgstore.db` **já descriptografado**.

Fluxo recomendado:

1. Restaurar o backup dentro do próprio WhatsApp/WhatsApp Business.
2. Exportar as conversas em `.txt` e usar `--whatsapp-export`; ou
3. Fornecer ao analisador um `msgstore.db` já descriptografado em formato SQLite e usar `--msgstore-db` ou `--whatsapp-db`.

Exemplo:

```bash
python3 kommo_lead_analyzer.py \
  --msgstore-db caminho/para/msgstore.db \
  --format html \
  --output relatorio_whatsapp_db.html
```

Se for passado um arquivo `.crypt14`, o CLI retorna uma mensagem explícita explicando que o arquivo está criptografado e precisa ser restaurado/exportado ou descriptografado fora do analisador.

## QR Code

Existem dois conceitos diferentes de QR Code:

### 1. QR oficial de coexistência / ativação

É o caminho recomendado. A clínica autoriza o número por um fluxo oficial da Meta/WhatsApp Business Platform ou de um provedor oficial. Depois disso, a coleta deve ser feita via webhook/API, e as mensagens podem ser salvas em JSON, CSV ou banco para análise.

### 2. QR do WhatsApp Web não oficial

É tecnicamente possível usar bibliotecas que simulam WhatsApp Web, mas isso não foi implementado na ferramenta porque é frágil para produção, pode cair sessão, quebrar com mudanças do WhatsApp Web e aumenta o risco de segurança/compliance com dados de pacientes.

## Estratégia prática

- Para histórico: `--whatsapp-export` ou `--msgstore-db`/`--whatsapp-db` descriptografado.
- Para operação nova e contínua: QR oficial/coexistência + webhook/API oficial + relatório automático.
- Para produção com dados sensíveis: evitar automação não oficial baseada em WhatsApp Web.
