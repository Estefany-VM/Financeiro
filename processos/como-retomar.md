# Como retomar o processo de emissão (inclusive em outro computador)

## Por que precisa do computador
O processo depende de ferramentas que só existem no computador da Estefany:
WhatsApp, Bling, Portal Nacional da NFS-e e Obsidian.
Uma sessão do Claude **na nuvem** só acessa o GitHub e o Google Drive.
Em 30/11/2026 o Remote Control do computador "Estefany" não liberou as pastas para a nuvem,
mesmo com o app atualizado (motivo não informado; a pasta fica em `G:\Meu Drive`, unidade do Google Drive).

## Opção A — Sessão no próprio computador (recomendada)
1. Abrir o **Claude Desktop** → aba **Code**.
2. Iniciar sessão com a pasta `G:\Meu Drive\Claude` (ou um clone deste repositório).
3. Colar o pedido:
   > Leia o CLAUDE.md, siga o processo de emissão e comece lendo o grupo do WhatsApp "Faturamento SSA Santos - Contas a Receber".
4. Deixar WhatsApp (Web/Desktop), Bling e Portal Nacional logados.

## Opção B — Adiantar pela nuvem (Passos 0 e 1 apenas)
1. WhatsApp → grupo "Faturamento SSA Santos - Contas a Receber" → ⋮ → Mais → **Exportar conversa → Sem mídia**.
2. Salvar o arquivo na pasta do Drive **"Claude - Emissão Notas SSA"**.
3. Informar ao Claude o nome da planilha de faturamento (se estiver no Drive).
4. O Claude separa as OS (com/sem pedido de compra) e cruza com a planilha.
5. A geração das notas (Bling / Portal Nacional) continua exigindo a Opção A.

## Em caso de troca de computador
1. Instalar o **Claude Desktop** e entrar na mesma conta.
2. Instalar o **Google Drive para computador** (para ter `G:\Meu Drive\Claude`) — ou clonar `Estefany-VM/Financeiro` do GitHub.
3. Fazer login no WhatsApp, Bling e Portal Nacional da NFS-e.
4. Instalar o Obsidian e abrir o vault (projeto `fiscal-notas-bling`).
5. Seguir a Opção A.

## Onde estão os registros (cópias)
- GitHub: `Estefany-VM/Financeiro` (processo + histórico mensal)
- Google Drive: pasta "Claude - Emissão Notas SSA"
- Local: `G:\Meu Drive\Claude`
- Obsidian: projeto `fiscal-notas-bling`

Tudo o que foi gerado/emitido fica em `historico/AAAA-MM.md` — é a memória entre sessões e evita duplicidade.
