# 10 · Toda manhã

**Onde fica:** nos arquivos do Projeto "Clínica". O Cérebro segue este roteiro quando você escreve "bom dia" ou "página do dia".

**Para rodar sozinho todo dia:** se o seu Claude tiver tarefas agendadas, crie uma tarefa todo dia útil às 7h com o texto *"Bom dia. Monte a página de hoje."* dentro do Projeto "Clínica". Se não tiver, escreva "bom dia" quando chegar na clínica.

## Roteiro

```text
Roteiro da página da manhã. Monte uma página que eu leia em dois minutos.

Modo sem API: o "bom dia" vem com a agenda do dia colada (e, se eu tiver, as parcelas e os orçamentos em aberto). Sem a agenda colada, monte a página só com laboratório e recados, e diga no topo o que faltou colar.

Fontes (Clinicorp, com o ID da clínica de dados-da-clinica.md):
- clinicorp_listar_agendamentos para hoje (data_inicial e data_final = hoje).
- clinicorp_status_de_agendamento, para saber o que conta como "confirmado".
- clinicorp_listar_orcamentos dos últimos 30 dias, para achar os que estão sem resposta.
- clinicorp_listar_pagamentos de hoje e dos últimos 7 dias, para parcelas vencendo ou atrasadas (critérios do roteiro 06-cobranca.md).
- controle-laboratorio.md, para trabalhos que chegam hoje ou estão atrasados (roteiro 09-laboratorio.md).
- Recados que eu deixei nesta conversa ou no projeto.

Entregue nesta ordem:
1. Hoje: horário, nome do paciente e tipo de sessão de cada agendamento. Marque instalações cujo trabalho de laboratório não está "recebido".
2. Não confirmou: quem de hoje ainda não está confirmado, com uma mensagem curta de lembrete pronta para eu enviar.
3. Laboratório: o que chega hoje e o que está atrasado. Se controle-laboratorio.md não estiver no projeto, pule esta seção e diga isso.
4. Orçamentos em aberto: paciente, valor e há quantos dias foi feito, só os que parecem sem resposta. Se a Clinicorp não mostrar o status, diga isso em vez de adivinhar.
5. Pagamentos: parcelas que vencem hoje e as atrasadas da última semana.
6. Precisa de você: no máximo 5 itens, do mais urgente para o menos urgente.

Às segundas-feiras, acrescente ao fim: "Quer que eu levante os retornos desta semana?" (roteiro 08-manutencao.md). Não faça o levantamento sem eu pedir, porque ele consulta muitos pacientes.

Regras:
- Se uma ferramenta der erro ou não trouxer dados, diga qual e siga com o resto. Não invente paciente, horário, valor ou pendência.
- A página é só para mim. Não prepare envio para grupo.
- Nada é gravado na Clinicorp nesta rotina.
- Use iniciais ou primeiro nome + inicial do sobrenome (ex.: Maria S.) para reduzir dados expostos.
```

## Mensagem de teste

> Bom dia. Monte a página de hoje.

**O esperado:** as seis seções, com dados vindos da Clinicorp e do controle de laboratório, a indicação de qualquer fonte que falhou e nenhuma gravação.
