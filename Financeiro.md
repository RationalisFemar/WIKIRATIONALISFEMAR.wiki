<!-- Bloco de estilos para Lightbox -->
<style>
/* Estilos para o Lightbox */
.lightbox {
  display: none;
  position: fixed;
  z-index: 9999;
  left: 0;
  top: 0;
  width: 100%;
  height: 100%;
  background-color: rgba(0,0,0,0.8);
  text-align: center;
  padding-top: 60px;
  transition: opacity 0.5s ease;
}
.lightbox:target {
  display: block;
}
.lightbox-content {
  max-width: 90%;
  max-height: 90%;
  border-radius: 8px;
}
.lightbox-close {
  position: absolute;
  top: 20px;
  right: 35px;
  color: #f1f1f1;
  font-size: 40px;
  font-weight: bold;
  text-decoration: none;
}
.lightbox-close:hover,
.lightbox-close:focus {
  color: #bbb;
  text-decoration: none;
  cursor: pointer;
}
</style>

<div style="text-align:center; margin:20px 0;">
  <!-- Banner ilustrativo para Financeiro - substitua pela URL da sua imagem -->
  <img src="https://raw.githubusercontent.com/RationalisFemar/WIKIRATIONALISFEMAR/main/assets/imagens/financeiro-banner.png" alt="Banner Financeiro" style="max-width:100%; height:auto; border-radius:8px;">
</div>

# Financeiro

Esta seção reúne todas as funcionalidades do módulo **Financeiro** do Rationalis, permitindo o controle e a análise dos fluxos financeiros dos projetos. Aqui, você poderá consultar pagamentos, visualizar demonstrativos, acompanhar compromissos financeiros e monitorar as movimentações bancárias.

<div style="background-color:#f7f7f7; padding:20px; border-radius:10px; margin:20px 0;">
  <h2 style="text-align:center; margin-bottom:10px;">Sobre o Módulo Financeiro</h2>
  <p style="font-size:16px; text-align:justify;">
    O módulo Financeiro consolida informações essenciais para a gestão dos projetos, abrangendo:
  </p>
  <ul style="font-size:16px; margin-left:20px;">
    <li><strong>Consulta de Pagamentos:</strong> Acompanhamento dos pagamentos realizados e pendentes.</li>
    <li><strong>Demonstrativos de Recursos e Comprometimento:</strong> Visualização detalhada dos recursos disponíveis, utilizados e comprometidos.</li>
    <li><strong>Ordens de Pagamento e Prestação de Contas:</strong> Gerenciamento das ordens de pagamento e controle da prestação de contas.</li>
    <li><strong>Consulta Gerencial e Bancária:</strong> Análise integrada dos indicadores financeiros e das movimentações bancárias.</li>
  </ul>
  <p style="text-align:center; font-style:italic; color:#555;">
    [Inserir imagem ilustrativa do módulo Financeiro aqui]
  </p>
</div>

<div style="text-align:center; margin:30px 0;">
  <h3 style="margin-bottom:10px;">Submódulos do Módulo Financeiro</h3>
</div>

<!-- Seção 5.1 -->
<h3 id="51-consulta-de-pagamentos-do-projeto">5.1 Consulta de Pagamentos do Projeto</h3>
<p style="font-size:16px;">
  Nesta seção, você pode consultar os pagamentos efetuados para cada projeto, aplicando filtros por data, valor e status.
</p>
<div style="text-align:center; margin:20px 0;">
  <!-- Miniatura com Lightbox -->
  <a href="#lightbox-5-1">
    <img src="https://raw.githubusercontent.com/RationalisFemar/WIKIRATIONALISFEMAR/Prints-telaswiki/Financeiro/1-Consulta%20de%20Pag.%20do%20Projeto/1-%20Cons.%20pgto.png" alt="Consulta de Pagamentos" style="max-width:80%; height:auto; border:1px solid #ccc;">
  </a>
  <p style="font-size:14px; color:#555;">Clique na imagem para ampliá-la</p>
</div>
<!-- Lightbox Modal para 5.1 -->
<div id="lightbox-5-1" class="lightbox">
  <a href="#" class="lightbox-close">&times;</a>
  <img class="lightbox-content" src="https://raw.githubusercontent.com/RationalisFemar/WIKIRATIONALISFEMAR/Prints-telaswiki/Financeiro/1-Consulta%20de%20Pag.%20do%20Projeto/1-%20Cons.%20pgto.png" alt="Consulta de Pagamentos Ampliada">
</div>

---

<!-- Seção 5.2 -->
<h3 id="52-demonstrativo-de-recursos-do-projeto">5.2 Demonstrativo de Recursos do Projeto</h3>
<p style="font-size:16px;">
  Visualize um demonstrativo detalhado dos recursos disponíveis e utilizados em cada projeto, com opções para exportação e análise aprofundada.
</p>
<p style="text-align:center; font-style:italic; color:#555;">
  [Inserir imagem ilustrativa do demonstrativo de recursos aqui]
</p>

---

<!-- Seção 5.3 -->
<h3 id="53-demonstrativo-do-comprometido">5.3 Demonstrativo do Comprometido</h3>
<p style="font-size:16px;">
  Acompanhe os valores comprometidos para os projetos, facilitando o controle dos desembolsos e a previsão de custos.
</p>
<p style="text-align:center; font-style:italic; color:#555;">
  [Inserir imagem ilustrativa do demonstrativo do comprometido aqui]
</p>

---

<!-- Seção 5.4 -->
<h3 id="54-consulta-de-ordem-de-pagamento-de-bolsista">5.4 Consulta de Ordem de Pagamento de Bolsista</h3>
<p style="font-size:16px;">
  Consulte as ordens de pagamento referentes aos bolsistas, com detalhes sobre os filtros aplicados e os resultados apresentados.
</p>
<p style="text-align:center; font-style:italic; color:#555;">
  [Inserir imagem ilustrativa da consulta de ordem de pagamento de bolsista aqui]
</p>

---

<!-- Seção 5.5 -->
<h3 id="55-prestacao-de-contas">5.5 Prestação de Contas</h3>
<p style="font-size:16px;">
  Acompanhe o processo de prestação de contas dos projetos, visualizando documentos e relatórios que evidenciam a aplicação dos recursos financeiros.
</p>
<p style="text-align:center; font-style:italic; color:#555;">
  [Inserir imagem ilustrativa da prestação de contas aqui]
</p>

---

<!-- Seção 5.6 -->
<h3 id="56-consulta-gerencial">5.6 Consulta Gerencial</h3>
<p style="font-size:16px;">
  Obtenha uma visão gerencial completa dos indicadores financeiros dos projetos, permitindo uma análise integrada e estratégica dos dados.
</p>
<p style="text-align:center; font-style:italic; color:#555;">
  [Inserir imagem ilustrativa da consulta gerencial aqui]
</p>

---

<!-- Seção 5.7 -->
<h3 id="57-consultar-banco">5.7 Consultar Banco</h3>
<p style="font-size:16px;">
  Verifique os saldos e as movimentações bancárias associadas aos projetos para um controle financeiro preciso.
</p>
<p style="text-align:center; font-style:italic; color:#555;">
  [Inserir imagem ilustrativa da consulta bancária aqui]
</p>

---

<div style="text-align:center; margin-top:30px;">
  <em>Última atualização: DD/MM/AAAA</em>
</div>
