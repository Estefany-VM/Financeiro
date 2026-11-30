# Processo — Emissão de Notas Fiscais (NF-e e NFS-e) — SSA

Status: CONFIRMADO pela Estefany em 30/11/2026 — FASE DE TESTE.

## Regra da fase de teste
- Faturamentos que mencionam PEDIDO DE COMPRA no grupo do WhatsApp → NÃO mexer. A Estefany faz esses manualmente até o processo estar 100% refinado.
- O Claude trata apenas as OS SEM pedido de compra.

## Passo 0 — Ler solicitações no WhatsApp
Ler o grupo "Faturamento SSA Santos - Contas a Receber" e listar todas as OS com pedido de faturamento.
Separar em duas listas: (a) sem pedido de compra → seguem o processo; (b) com pedido de compra → só listar, a Estefany faz.

## Passo 1 — Cruzar com a planilha de faturamento
Comparar a lista (a) com a planilha preenchida pela Estefany.
- OS no grupo e ausente da planilha → NÃO emitir. Apenas avisar a Estefany; ela inclui na planilha e dá o ok para faturar.
- Considerar para emissão as linhas com "FATURAR? SIM".

## Passo 2 — Verificar duplicidade
Antes de gerar, conferir se a nota já existe:
- NF-e → Bling
- NFS-e → Portal Nacional
Se já existir, não gerar e registrar no histórico.

## Passo 3 — Gerar as notas (em lote)
- NF-e (peças/produtos) → Bling
- NFS-e (serviços) → Portal Nacional
- Gerar TODAS as notas liberadas de uma vez, sem pedir aprovação uma a uma.
- O Claude deixa as notas em RASCUNHO/PENDENTE. Quem revisa e transmite (emite) é SEMPRE a Estefany.

## Passo 4 — Padrão obrigatório de observações (NF-e e NFS-e)
`OS xxxx - EQUIPAMENTO xxxx - PEDIDO DE COMPRA xxxx`
- "PEDIDO DE COMPRA xxxx" só aparece quando houver.
- Na NFS-e, acrescentar os serviços realizados separados por `/`.

## Passo 5 — Registrar no histórico
O histórico é um arquivo (`historico/AAAA-MM.md`) que serve de memória entre sessões e evita duplicidade.
Anotar: OS, cliente, tipo de nota, número, série, status (rascunho / emitida pela Estefany / não gerada e motivo).

## Passo 6 — Relatório final para a Estefany
Ao terminar, enviar resumo com:
- Notas geradas (para ela revisar e emitir)
- OS ausentes da planilha (aguardando inclusão e ok)
- OS com pedido de compra (deixadas para ela)
- Notas já existentes (puladas)
