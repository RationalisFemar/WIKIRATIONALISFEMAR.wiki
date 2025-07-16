# Solicitação de Bolsistas

## Visão Geral

A funcionalidade de **Solicitação de Bolsistas** permite o registro, edição, consulta e cancelamento de solicitações relacionadas à contratação de bolsistas vinculados a projetos gerenciados no sistema Rationalis. A ferramenta é utilizada tanto por usuários internos quanto externos e exige o preenchimento completo dos dados do bolsista e do projeto associado.

![Tela Incluir CPF](https://github.com/RationalisFemar/WIKIRATIONALISFEMAR/blob/Prints-telaswiki/4-Aquisi%C3%A7%C3%A3o/Solicitar%20Bolsista/FireShot%20Capture%20060%20-%20Incluir%20CPF%20do%20Bolsista%20-%20%5B192.168.0.13%5D.png?raw=true)

---

### Inclusão/Alteração de Solicitação

Permite o cadastro de um novo bolsista ou alteração de uma solicitação existente.

![Tela Inclusão ou Alteração](https://github.com/RationalisFemar/WIKIRATIONALISFEMAR/blob/Prints-telaswiki/4-Aquisi%C3%A7%C3%A3o/Solicitar%20Bolsista/editadas/01%20-%20Inclus%C3%A3o_Altera%C3%A7%C3%A3o%20de%20Solicita%C3%A7%C3%A3o%20de%20Bolsista%20-%20%5B192.168.0.13%5D.png?raw=true)

Campos obrigatórios:

- **Projeto**
- **Fase**
- **Data de início da bolsa**
- **Data de fim da bolsa**
- **Valor mensal**
- **Descrição das atividades**
- **Dados pessoais do bolsista**:
  - Nome, CPF, PIS, RG, UF, Órgão Expedidor, Data de Expedição, Nome da mãe e do pai
  - Data de nascimento, sexo, naturalidade, estrangeiro (sim/não)
  - Endereço completo: Logradouro, número, complemento, bairro, município, UF, CEP
  - Telefones e e-mail
- **Dados bancários**:
  - Banco, Agência, Conta, Tipo de Conta, Estado Civil, Raça, Número NIS/PIS, Título de Eleitor

---

### Confirmação e Envio

Após o preenchimento, o botão `SALVAR` armazena os dados do preenchimento permitindo assim a edição futura ou o envio dos dados para inclusão no fluxo de aprovação. 

Após o envio, a solicitação pode ser visualizada em formato detalhado:

![Tela Visualização da Solicitação](https://github.com/RationalisFemar/WIKIRATIONALISFEMAR/blob/Prints-telaswiki/4-Aquisi%C3%A7%C3%A3o/Solicitar%20Bolsista/editadas/02%20-%20Solicita%C3%A7%C3%A3o%20de%20Bolsista%20-%20%5B192.168.0.13%5D.png?raw=true)
---

No topo da página é apresentado um resumo visual do fluxo da solicitação. 
Logo abaixo serão exibidos outros detalhes como:

- Nome do solicitante
- Projeto, fase, datas, valor total e mensal
- Dados do bolsista
- Situação da solicitação: Detalhes específicos do fluxo atualizado.
- Abas adicionais:
  - **Anexos**
  - **Ordem de Pagamento de Bolsista**
  - **Histórico**



---

## Situações da Solicitação

As solicitações de bolsistas podem estar em um dos seguintes estados:

- **Em emissão**: O usuário está preenchendo a solicitação.
- **Aguardando autorização**: A solicitação foi enviada e aguarda autorização do responsável interno.
- **Aguardando RH**: A solicitação chegou à etapa de análise pelo Recursos Humanos.
- **Aguardando RH**: A solicitação chegou à etapa de análise pelo Recursos Humanos.
- **Em Atendimento**: A solicitação está sendo processada.
- **Pedido Gerado**: A ordem de pagamento foi emitida.
- **Atendido**: Processo finalizado com sucesso.
- **Negado**: A solicitação foi recusada por um dos setores envolvidos.
- **Cancelado**: A solicitação foi anulada por iniciativa do usuário ou automaticamente pelo sistema.

---

## Abas Secundárias

### Anexos

Área onde o solicitante pode adicionar documentos comprobatórios ou complementares. O botão `+ INCLUIR ANEXO` permite a adição de arquivos.

### Ordem de Pagamento de Bolsista

Consulta interna das ordens de pagamento geradas para a solicitação selecionada.

![Aba Ordem de pagamento de bolsista](https://github.com/RationalisFemar/WIKIRATIONALISFEMAR/blob/99b810264afdd8e4ccb238c797d95439685fd03c/4-Aquisi%C3%A7%C3%A3o/Solicitar%20Bolsista/editadas/FireShot%20Capture%20084%20-%20Solicita%C3%A7%C3%A3o%20de%20Bolsista%20-%20%5B192.168.0.13%5D.png)

### Histórico

Lista os eventos registrados no processo, incluindo data, ação e responsável.

---

### Cancelamento de Solicitação

Antes da etapa final, é possível cancelar a solicitação mediante justificativa obrigatória.

![Tela Cancelamento](https://github.com/RationalisFemar/WIKIRATIONALISFEMAR/blob/Prints-telaswiki/4-Aquisi%C3%A7%C3%A3o/Solicitar%20Bolsista/FireShot%20Capture%20064%20-%20Cancelamento%20de%20Solicita%C3%A7%C3%A3o%20-%20%5B192.168.0.13%5D.png?raw=true)

Campos apresentados:

- **Número da Solicitação**
- **Tipo**
- **Situação atual**
- **Projeto**
- **Campo de Justificativa de Cancelamento**

Botões disponíveis:

- `CONFIRMAR` — executa o cancelamento
- `DESISTIR` — retorna sem cancelar

---

## Botões de Ação

- `VOLTAR`: Retorna para a tela anterior.
- `ALTERAR`: Permite modificar os dados da solicitação.
- `ENVIAR`: Submete a solicitação.
- `CANCELAR SOLICITAÇÃO`: Abre a tela de justificativa de cancelamento.

---

_Última atualização: 16/07/2025_
