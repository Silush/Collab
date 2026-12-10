# Runbook: sessão travada ou ambiente errado

Criado em 10/12/2026. Use quando uma sessão do Claude parecer "travada".

## 1. Diagnóstico em 30 segundos (Linux da nuvem)

```bash
uptime; free -m; df -h /
ps -eo pid,ppid,stat,etime,pcpu,pmem,args --sort=-pcpu | head -15
ps -eo pid,stat,etime,args | awk '$2 ~ /^[ZDT]/'
```

| Sintoma | Causa provável | Ação |
|---|---|---|
| Processo em estado Z, D ou T | Zumbi, I/O preso ou parado | Encerrar só o que a própria sessão iniciou, pelo PID |
| `Avail` 0 no disco | Cota de disco gasta | Apagar cache e build próprios |
| Memória livre baixa | Processo próprio preso | Encerrar pelo PID |
| Tudo normal e a tarefa não anda | Bloqueio de ambiente, não de processo | Ver seção 2 |

Regra: nunca encerrar processo que a sessão não iniciou (process_api, environment-manager, claude).

## 2. Causa real do travamento das rotinas do Gandalf (12/11 a 10/12)

O bloqueio nunca foi processo. Foi ambiente:

- A sessão rodou na nuvem, sem `~/.collab/telegram.env` (token) e sem `~/Collab`
- Tarefas agendadas do Desktop só funcionam no Mac do Sam
- Tarefa criada na nuvem falha no envio e aciona a regra das 2 falhas

## 3. Checklist antes de qualquer rotina de Telegram

1. `ls ~/.collab/telegram.env` existe? Se não, parar. Não criar tarefa
2. `ls ~/Collab/CLAUDE.md` existe? Se não, clonar ou trocar de branch
3. `list_computer_folders` mostra o Mac online? Se não, pedir ao Sam para rodar no Desktop
4. Só então criar, reativar e rodar as tarefas, e registrar no log

## 4. Aprendizados

- Verificar o ambiente primeiro, antes de planejar passos
- Não criar tarefa que sabidamente vai falhar, para não gastar as 2 falhas
- Token nunca em arquivo do projeto, Notion ou chat

**Próximo passo:** rodar o pedido do Gandalf numa sessão do Desktop no Mac.
