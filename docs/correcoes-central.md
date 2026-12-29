# Correções da Central Collab Agêntica (lista para aprovação, 29/12/2026)

Base: leitura da Central em 29/12/2026 (atualizada em 28/12 às 18h25, estado "atenção"). Nada foi alterado. Cada item só é executado depois do OK do Sam.

## Prioridade alta

| # | Item | Evidência | Correção proposta | Quem executa | Precisa de OK |
|---|---|---|---|---|---|
| 1 | Auditoria diária sem medição de 22 a 27/12 | Central: última em 21/12 às 19h40 | Diagnosticar só leitura: a tarefa está ligada? Qual foi a última execução e o erro? Depois religar ou corrigir | Claude diagnostica. Sam religa, se estiver pausada | Diagnóstico: não. Religar: sim |
| 2 | SDR Instagram fechou com 0 envios e o motivo ainda cita o Chrome | Central: concluído em 28/12 às 17h39, sem envios | Conferir o pedido no cockpit @samoraleal e o Chrome do Ubuntu (aberto, extensão ativa) | Sam (Ubuntu). Claude lê o pedido | Não |
| 3 | Resumo do Gandalf não leu o Trello em 29/12 | Log de 29/12: busca vazia, quadros não lidos | Definir a leitura do quadro "Produção de Conteúdo Collab" pelo Chrome do Ubuntu (o conector não enxerga, o Sam é convidado) e dizer isso no texto da rotina | Claude escreve o ajuste. Sam cola na tarefa local | Sim |
| 4 | Recarga automática de saldo de anúncios do @samoraleal com falha | Central: dado de 05/12, nunca remedido | Conferir forma de pagamento e saldo no Meta. Sem ação financeira por agente | Sam | Sim |

## Prioridade média

| # | Item | Evidência | Correção proposta | Quem executa | Precisa de OK |
|---|---|---|---|---|---|
| 5 | Posts com data vencida ainda como "Agendado" nos cockpits | Revisão de 10/12: 15 no Collab e dezenas no @samoraleal. Sem resposta ao pedido de conciliação | Conferir na rede o que saiu de fato e atualizar o status. Só status, nunca texto nem número | Fila do Ubuntu, a pedido do Sam | Sim |
| 6 | Medição de consumo suspeita | Central: Ajustes e Collab Tech com os mesmos tokens desde 23/12 | O script de medição lê a transcrição mais recente do computador, que pode ser sempre a mesma. Medir pela sessão da própria execução | Claude escreve o ajuste. Sam aplica nas tarefas | Sim |
| 7 | Supervisor marca "ok" quando não deveria | SDR Instagram ok com 0 envios e motivo de Chrome. Itens de 05/12 aparecem sem aviso de idade | Regras novas: concluído com 0 envios e motivo de navegador vira "atenção". Dado com mais de 3 dias vira "não medido" | Claude altera o prompt do Supervisor | Sim |
| 8 | Blocos de CRM (03/12) e tráfego (23/12) parados | Central | Descobrir qual rotina escreve cada bloco e se continua ligada. Se ninguém escreve, decidir entre religar ou remover o bloco do painel | Claude diagnostica | Diagnóstico: não. Mudança: sim |

## Prioridade baixa

| # | Item | Evidência | Correção proposta | Quem executa | Precisa de OK |
|---|---|---|---|---|---|
| 9 | Laís (WhatsApp API) sem conversa em 24 h e sem orientação pelo cockpit | Central | Confirmar se é pausa do fim de ano ou falha | Sam | Não |
| 10 | Agendador e Laís com dado de 05/12 | Central | Entram na regra do item 7 | Claude | Junto com o 7 |

## Ordem sugerida
1. Itens 1 e 2 (diagnóstico, sem risco).
2. Itens 3 e 4 (dependem de você).
3. Itens 6, 7 e 8 (ajustes nas rotinas, uma por vez).
4. Item 5 (conciliação de posts, com o Ubuntu conectado).
5. Itens 9 e 10.

## Limites
- Nenhum número da Central é reescrito sem fonte (linha vermelha "Alterar número").
- Nenhuma tarefa é pausada, religada ou apagada sem o OK do Sam.
- Ação financeira (item 4) é sempre do Sam.
