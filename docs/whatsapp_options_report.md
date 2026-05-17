# Relatório — Opções para analisar WhatsApp no lugar do Kommo

## Objetivo

Substituir ou complementar a análise atual de leads do Kommo por uma fonte baseada em WhatsApp, mantendo a capacidade de gerar relatórios de prioridade, origem, etapa do funil, tempos de resposta e oportunidades de follow-up.

A decisão principal é **como obter as conversas do WhatsApp** de forma segura, estável e permitida. Existem quatro caminhos práticos:

1. **WhatsApp Business Platform / Cloud API oficial da Meta**.
2. **Coexistência com WhatsApp Business App via QR Code oficial**.
3. **Exportação manual de conversas ou arquivos de backup**.
4. **Integrações não oficiais via WhatsApp Web / QR Code**.

## Resumo executivo

| Opção | Melhor uso | Vantagens | Limitações | Recomendação |
| --- | --- | --- | --- | --- |
| Cloud API oficial | Operação contínua, webhooks, automação e relatórios diários | Estável, escalável, oficial, permite webhooks | Normalmente começa a capturar bem a partir da ativação; exige configuração Meta/WABA | **Melhor para produção** |
| Coexistência via QR Code oficial | Manter o número no WhatsApp Business App e conectar também à API | Menor ruptura operacional; autorização por QR Code | Disponibilidade depende das regras/fluxos da Meta e do provedor | **Melhor se a clínica precisa continuar usando o app** |
| Exportação manual de chats | Carga histórica pontual para análise | Simples para começar; não exige API | Trabalho manual, pode faltar mídia/metadados, difícil automatizar | **Bom para histórico inicial** |
| Backup do WhatsApp | Tentativa de recuperar histórico completo | Pode conter histórico amplo | Backups Google/iCloud são criptografados e não são uma integração analítica direta | **Usar com cautela; não contar como integração principal** |
| WhatsApp Web não oficial | Protótipo rápido com QR Code | Rápido e barato no curto prazo | Risco de bloqueio, instabilidade, segurança e compliance | **Evitar em produção** |
| Provedor BSP/inbox | Ter API + painel multiatendente pronto | Menos implementação própria | Custo mensal e lock-in | **Boa opção se quiser velocidade** |

## Opção 1 — WhatsApp Business Platform / Cloud API oficial

A Cloud API é o caminho oficial para integrar sistemas ao WhatsApp Business Platform. A aplicação recebe mensagens por **webhooks**, envia respostas pela API e consegue armazenar as conversas em uma base própria para gerar relatórios.

### Como funcionaria

1. Criar/configurar uma conta Meta Business e uma WhatsApp Business Account (WABA).
2. Conectar um número de telefone autorizado.
3. Configurar token de acesso, `phone_number_id` e webhook público HTTPS.
4. Armazenar cada mensagem recebida/enviada em uma base própria.
5. Adaptar o analisador atual para ler essa base em vez dos arquivos/API do Kommo.

### O que conseguimos medir

- Mensagens recebidas e enviadas a partir da ativação.
- Tempo até primeira resposta.
- Leads sem resposta.
- Palavras de intenção de compra, objeções e urgência.
- Especialidade, unidade/cidade e convênio/particular por texto.
- Status de entrega/leitura quando disponível pelo webhook.
- Conversas que exigem template para reativação fora da janela de atendimento.

### Pontos de atenção

- A API oficial não deve ser tratada como um “backup completo retroativo” de todas as conversas antigas do aplicativo.
- Para enviar mensagens proativas ou reabrir conversas fora da janela permitida, normalmente é necessário usar templates aprovados.
- Exige cuidado com LGPD, consentimento, retenção e controle de acesso, especialmente por serem dados de saúde.

### Quando escolher

Escolher esta opção se o objetivo é ter uma integração estável, auditável e preparada para relatórios automáticos recorrentes.

## Opção 2 — Coexistência com WhatsApp Business App via QR Code oficial

Em alguns fluxos da Meta/Business Platform, é possível conectar um número que continua sendo usado no **WhatsApp Business App** e, ao mesmo tempo, habilitar integração com a plataforma. Esse fluxo pode usar autorização por **QR Code** durante o onboarding.

### Diferença importante

Este QR Code **não é o mesmo** que usar WhatsApp Web de forma não oficial. A coexistência é um fluxo oficial de onboarding da plataforma. Já as bibliotecas que controlam o WhatsApp Web por sessão de navegador são outro caminho, com riscos maiores.

### Como funcionaria

1. A clínica mantém o uso diário do WhatsApp Business App.
2. Durante o onboarding da plataforma, o responsável autoriza a conexão do número por QR Code.
3. A integração passa a receber eventos/mensagens permitidos pela plataforma.
4. O analisador consome a base gerada pelos webhooks.

### Vantagens

- Menor mudança para a equipe comercial/atendimento.
- Pode reduzir o risco operacional de migrar tudo de uma vez.
- Permite começar a criar base estruturada para relatórios.

### Limitações

- A disponibilidade do fluxo pode variar conforme país, tipo de conta, número, provedor e regras atuais da Meta.
- Pode não entregar todo o histórico anterior automaticamente.
- Ainda exige infraestrutura para webhook, armazenamento e segurança.

### Quando escolher

Escolher esta opção se o número atual é crítico, a equipe precisa continuar no app, e a prioridade é conectar relatórios sem trocar imediatamente o processo de atendimento.

## Opção 3 — Exportação manual de conversas

O WhatsApp permite exportar conversas em arquivos de texto, geralmente por conversa individual, com ou sem mídia. Esses arquivos podem ser transformados em um formato normalizado para o analisador.

### Como funcionaria

1. Exportar chats relevantes do WhatsApp/WhatsApp Business.
2. Receber arquivos `.txt` e, opcionalmente, mídia anexada.
3. Rodar um conversor para transformar cada chat em mensagens normalizadas:
   - `contact_name`
   - `phone`
   - `timestamp`
   - `direction` (`incoming`/`outgoing`, quando inferível)
   - `text`
   - `attachment_type`
4. Gerar relatório histórico.

### Vantagens

- Bom caminho para uma análise inicial do histórico.
- Não exige aprovação de API para começar.
- Permite validar se o relatório realmente ajuda antes de investir na integração definitiva.

### Limitações

- Processo manual e difícil de escalar.
- Pode haver limites no volume exportado ou diferenças entre Android/iOS.
- A identificação de direção da mensagem pode depender do nome configurado no aparelho.
- Nem sempre preserva todos os metadados necessários para métricas avançadas.

### Quando escolher

Escolher esta opção para uma **carga histórica pontual** ou prova de valor. Não é ideal para relatório diário automático.

## Opção 4 — Arquivo de backup do WhatsApp

Backups do WhatsApp em Google Drive, iCloud ou backup local foram criados para restauração no aplicativo, não para análise externa. Em geral, eles são criptografados e não funcionam como uma API simples para BI.

### O que é possível

- Usar o backup para restaurar conversas no próprio WhatsApp/WhatsApp Business.
- Depois da restauração, exportar chats manualmente se for necessário gerar uma análise histórica.
- Ler um `msgstore.db` já descriptografado em formato SQLite com `--msgstore-db` ou `--whatsapp-db`.
- Em alguns cenários técnicos específicos, extrair dados locais pode ser possível, mas isso exige acesso ao aparelho, chaves/credenciais, cuidado jurídico e validação de segurança.

### Riscos

- Pode violar políticas internas, privacidade ou expectativa dos pacientes se feito sem governança.
- Pode ser frágil, dependente de sistema operacional e versão do app.
- Não é uma estratégia confiável para operação contínua.

### Quando escolher

Usar apenas como apoio para recuperar histórico, nunca como integração principal.

## Opção 5 — Provedores BSP ou plataformas de inbox

Outra opção é contratar um provedor oficial ou plataforma de atendimento que já opere sobre a WhatsApp Business Platform. Exemplos de categorias: BSPs, CRMs com WhatsApp oficial, inbox multiatendente e automação.

### Vantagens

- Onboarding, templates, webhooks e painel de atendimento geralmente vêm prontos.
- Menos trabalho técnico interno.
- Pode oferecer multiatendimento, tags, filas e relatórios básicos.

### Limitações

- Custo mensal e custo por conversa/mensagem.
- Dependência do fornecedor.
- Exportação de dados pode variar muito por provedor.

### Quando escolher

Escolher se a prioridade é velocidade operacional e atendimento multiusuário, não necessariamente construir tudo internamente.

## Opção 6 — WhatsApp Web / QR Code não oficial

Existem bibliotecas que conectam ao WhatsApp Web via QR Code e capturam mensagens simulando uma sessão web. Essa alternativa costuma parecer atraente porque usa o número atual e começa rápido.

### Vantagens

- Protótipo rápido.
- Pode capturar mensagens que aparecem na sessão web.
- Menor custo inicial.

### Problemas

- Não é o caminho oficial de integração empresarial.
- Pode quebrar com mudanças do WhatsApp Web.
- Pode derrubar sessão, exigir novo QR Code ou bloquear automações suspeitas.
- Maior risco de segurança, privacidade e compliance.
- Frágil para dados sensíveis de saúde.

### Quando escolher

Somente para teste interno controlado e de curta duração, sem dados sensíveis reais. Não recomendado para produção.

## Arquitetura recomendada para o relatório

A melhor arquitetura é separar a coleta da análise:

```text
WhatsApp / Provedor / Exportação
        ↓
Conector de ingestão
        ↓
Tabela normalizada de mensagens e contatos
        ↓
Analisador de leads
        ↓
Relatório Markdown / HTML / CSV / JSON
```

### Modelo mínimo de dados

| Campo | Descrição |
| --- | --- |
| `conversation_id` | ID interno da conversa |
| `contact_name` | Nome do paciente/lead, se disponível |
| `phone` | Telefone normalizado |
| `message_id` | ID da mensagem na origem |
| `timestamp` | Data/hora da mensagem |
| `direction` | Entrada ou saída |
| `text` | Conteúdo textual |
| `media_type` | Imagem, áudio, documento, vídeo, se houver |
| `source` | `cloud_api`, `coexistence`, `export`, `backup`, `provider` |
| `agent` | Atendente ou sistema, se disponível |
| `status` | Enviada, entregue, lida, falha, quando disponível |

## Adaptação do analisador atual

O analisador atual já trabalha com conceitos que podem ser reaproveitados:

- Detecção de intenção de compra.
- Objeções.
- Urgência.
- Sentimento negativo.
- Especialidade médica.
- Cidade/unidade.
- Convênio ou particular.
- Paciente novo ou retorno.
- Tempo sem resposta.
- Ranking de prioridades.

O principal trabalho técnico é criar um **conector WhatsApp → formato normalizado**. Depois disso, o mesmo relatório pode ser gerado com pequenas adaptações nos nomes dos campos.

## Plano sugerido por fases

### Fase 1 — Validação com histórico exportado

- Exportar 20 a 50 conversas reais ou anonimizadas.
- Criar parser para `.txt` exportado do WhatsApp.
- Gerar um primeiro relatório estático.
- Validar se as categorias e prioridades fazem sentido para a equipe.

### Fase 2 — Integração oficial para mensagens novas

- Escolher entre Cloud API direta, coexistência oficial ou BSP.
- Configurar webhook e armazenamento.
- Capturar mensagens novas continuamente.
- Gerar relatório diário/semana automaticamente.

### Fase 3 — Operação e governança

- Definir retenção de dados.
- Mascarar ou anonimizar dados sensíveis nos relatórios.
- Controlar acesso ao HTML/CSV.
- Criar alertas para leads vencidos sem resposta.
- Documentar consentimento e finalidade de tratamento de dados.

## Recomendação final

Para a clínica, a melhor combinação é:

1. **Curto prazo:** usar exportação manual de chats para gerar um relatório histórico e validar o valor do modelo.
2. **Médio prazo:** ativar WhatsApp Business Platform oficial, preferencialmente com coexistência por QR Code se a equipe precisar continuar no app atual.
3. **Longo prazo:** manter base própria de mensagens via webhook e usar o analisador para relatórios automáticos, alertas e priorização diária.

A opção de backup deve ser considerada apenas como apoio para recuperação de histórico; a ferramenta lê `msgstore.db` descriptografado, mas não descriptografa `msgstore.db.crypt14` diretamente. A opção de WhatsApp Web não oficial deve ser evitada para produção, principalmente por envolver dados de pacientes e risco operacional.

## Fontes oficiais e referências úteis

- Meta — WhatsApp Business Platform / Cloud API: <https://developers.facebook.com/docs/whatsapp/cloud-api/get-started>
- Meta — Webhooks da WhatsApp Business Platform: <https://developers.facebook.com/docs/whatsapp/cloud-api/webhooks>
- WhatsApp Help Center — Vincular dispositivos por QR Code: <https://faq.whatsapp.com/1317564962315842>
- WhatsApp Help Center — Exportar histórico de conversa: <https://faq.whatsapp.com/1180414079177245>
- WhatsApp Help Center — Backups criptografados: <https://faq.whatsapp.com/490592613091019>
