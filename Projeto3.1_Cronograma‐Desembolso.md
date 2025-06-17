# Cronograma de Desembolso

## Visão geral

A funcionalidade **Cronograma de Desembolso** permite consultar o histórico e a previsão de repasses financeiros para um determinado projeto. O módulo oferece filtros por datas, instrumentos jurídicos, fases do projeto e permite visualizar totais globais, faturados, recebidos e a receber.

A tela também apresenta uma tabela com os registros detalhados dos desembolsos, com possibilidade de exportação dos dados em Excel e PDF.

<div style="text-align:center; margin-top:20px;">
  <img src="https://github.com/RationalisFemar/WIKIRATIONALISFEMAR/blob/Prints-telaswiki/3-Cadastro/Cronograma%20Desembolso/Editadas/01%20-%20Consulta%20de%20Cronograma%20de%20Desembolso%20-%20%20PREENCHIDO%20%5B192.168.0.13%5D.png" style="max-width:100%; height:auto; border-radius:8px;">
</div>

---

## Campos de Consulta

- **Projeto:** Nome do projeto (campo obrigatório).
- **Fase:** Código da fase do projeto.
- **Instrumento Jurídico/Aditivo:** Seleção de contrato ou termo aditivo.
- **Dt Recebimento De / Até:** Período para filtrar os registros de recebimentos.
- **Período (De / Até):** Faixa de datas para consulta dos valores programados.

---

## Indicadores Automáticos

Após a execução da consulta, são apresentados os seguintes totais:

- **Total Global**
- **Total a Faturar**
- **Total Faturado**
- **Total Abatido**
- **Total a Receber**
- **Total Recebido**

Esses indicadores refletem a situação financeira do projeto com base nos critérios filtrados.

---

## Tabela de Resultados

Após clicar em **CONSULTAR**, uma tabela exibe os resultados por linha:

| Data Prevista | Valor Previsto | Projeto             | Situação  | NFS-e | Data de Recebimento | Valor Recebido | Ação             |
|---------------|----------------|----------------------|-----------|-------|----------------------|-----------------|------------------|
| 03/02/2025    | R$ 00.000.000,00| PROJETO TESTE FEMAR  | Faturado  | -     | 03/02/2025           | R$ 00.000.000,00| VER RECEBIMENTOS |

<div style="text-align:center; margin-top:20px;">
  <img src="https://github.com/RationalisFemar/WIKIRATIONALISFEMAR/blob/Prints-telaswiki/3-Cadastro/Cronograma%20Desembolso/Editadas/02%20-%20Consulta%20de%20Cronograma%20de%20Desembolso%20-%20%20PREENCHIDO+VER%20RECEBIMENTOS%20%5B192.168.0.13%5D.png" style="max-width:100%; height:auto; border-radius:8px;">
</div>

---

## Visualização de Recebimentos

Ao clicar em **VER RECEBIMENTOS**, uma nova seção se expande abaixo da tabela principal, apresentando os seguintes dados:

| Número Compensação | Data da Compensação | Valor Recebido | Abatimento |
|--------------------|---------------------|----------------|------------|
| 0.000.000.000      | 03/02/2025          | R$ 00.000.000,00| R$ 0,00     |

Essa funcionalidade permite rastrear exatamente quais recebimentos estão vinculados a uma data prevista e comprovar os valores efetivamente recebidos ou abatidos.

---

## Funcionalidades Adicionais

- **Exportação:** Os dados podem ser exportados em formato `.xlsx` (Excel) ou `.pdf`.
- **Botões de Ação:**
  - **CONSULTAR:** Executa a busca com base nos filtros definidos.
  - **LIMPAR:** Remove os filtros aplicados.
  - **VOLTAR:** Retorna à tela anterior.

---

## Observação

Os valores e datas exibidos na imagem são fictícios e utilizados apenas para fins ilustrativos.

---

<div style="text-align:center; margin-top:30px;">
  <em>Última atualização: DD/MM/AAAA</em>
</div>
