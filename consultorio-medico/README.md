# Consultório médico · WhatsApp

Instruções prontas para o Claude Desktop ser o WhatsApp de um consultório médico sem secretária: tira dúvidas administrativas, recebe pedidos de horário e de documento, separa as urgências e entrega a lista de pendências no fim do dia.

A versão para clínica odontológica, ligada à Clinicorp, fica em [`../agentes/`](../agentes/).

| Arquivo | O que é | Onde vai |
| --- | --- | --- |
| [`whatsapp.md`](whatsapp.md) | As instruções do WhatsApp e as mensagens de teste | Instruções do projeto (só o bloco de texto) |
| [`dados-do-consultorio.md`](dados-do-consultorio.md) | Endereço, horários, valores, convênios, o que levar, pasta do Drive | Arquivos do projeto (preencha antes) |

## Montagem (cerca de 15 minutos)

1. **Preencha** `dados-do-consultorio.md`. O que ficar em branco o WhatsApp responde com "vou confirmar".
2. **Prepare a pasta do Drive** com as respostas prontas, um documento por assunto, com o assunto no nome (ex.: "Preparo para exame X", "Reembolso").
3. **Ligue o conector do Google Drive** no Claude Desktop (Configurações → Conectores) e confira se ele enxerga a pasta.
4. **Crie o Projeto "Consultório"** no Claude Desktop.
5. **Instruções do projeto:** cole o bloco de texto de `whatsapp.md`.
6. **Arquivos do projeto:** suba `dados-do-consultorio.md`.
7. **Teste** com as mensagens de teste de `whatsapp.md`, na ordem.

## Como fica o dia

- Abra uma conversa nova no Projeto de manhã e use a mesma o dia todo.
- Cole cada mensagem de paciente. Envie o que vier marcado ENVIE AGORA ou PODE ENVIAR; revise o resto.
- Quando resolver algo, avise na conversa ("marquei o Carlos quinta 9h"), para sair da lista.
- No fim do dia, escreva "fim do dia".

## Agenda e Documentos

O WhatsApp não marca horário nem prepara documento. Ele entrega os blocos **PARA AGENDA** e **PARA DOCUMENTOS** já preenchidos. Por enquanto, você usa esses blocos para marcar na sua agenda ou para fazer o documento. Quando houver agentes de Agenda e de Documentos para o consultório, eles recebem esses mesmos blocos.

## Limites

- **Não é automático.** O Claude Desktop não lê nem envia mensagens de WhatsApp. Responder sozinho, a qualquer hora, exige integrar a API do WhatsApp Business, o que estas instruções não fazem. Até lá, quem cola e envia é você.
- **Urgência fora do horário.** Como você é quem cola, a orientação de urgência só chega ao paciente quando você vê a mensagem. Deixe uma mensagem de ausência no WhatsApp Business com o aviso de urgência (ex.: "Em caso de urgência, procure o pronto-socorro mais próximo ou ligue 192.").
- **Memória.** O Projeto não lembra outras conversas. A lista do fim do dia só cobre a conversa do dia.

## Checklist antes de usar com pacientes

- [ ] Endereço sai sempre com ponto de referência e link do mapa.
- [ ] Nenhum valor, convênio, horário ou regra fora de `dados-do-consultorio.md` e do Drive.
- [ ] Pedido de horário gera o bloco PARA AGENDA, sem oferecer horário.
- [ ] Pedido de documento gera o bloco PARA DOCUMENTOS, sem prazo não aprovado.
- [ ] Dúvida clínica, exame e dose recebem "avaliado na consulta" e oferta de horário.
- [ ] Dor no peito, falta de ar e os demais sinais geram URGENTE, pronto-socorro ou 192 e ENVIE AGORA.
- [ ] Ideia de se machucar inclui o CVV 188.
- [ ] "fim do dia" traz a lista em cinco grupos.
- [ ] O(a) médico(a) revisou a lista de sinais de urgência e a mensagem de urgência.
