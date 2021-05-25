# db-megasena

Scripts para criação, atualização e consultas a DB dos concursos da Mega-Sena com utilização do <a href="http://www.sqlite.org" title="clique para acessar o website do SQLite">SQLite</a> mais extensões carregáveis, viabilizando analises estatísticas via <a href="http://www.r-project.org/" title="clique para acessar o website do R Statistical Computing...">R Statistical Computing Environment</a> ou similar.

A versão mais recente contempla a mudança na oferta dos dados públicos (_série temporal dos concursos_) de 06/05/2021.

> **Reinstale o corrente upgrade e delete o arquivo do DB – <em>megasena.sqlite</em> – que será recriado com novo esquema e preenchido na primeira execução do novo script de atualização – <em>atualiza-db.sh</em>.**

## Uso Corriqueiro

Após a montagem do projeto conforme documentado na página do wiki sobre <a href="https://github.com/dekassegui/db-megasena/wiki/Depend%C3%AAncias" title="clique para acessar o documento">Dependências</a>:

  1. Execute o script que baixa os dados do site da <a href="http://loterias.caixa.gov.br/wps/portal/loterias/landing/megasena" title="link do download no final da página">Caixa Econômica Federal > Loterias > Mega-Sena</a> para atualizar/criar o DB da MegaSena se necessário:

  > <code>prompt/ <strong>./atualiza-db.sh</strong></code>

  2. Execute o script que gera o documento *megasena.html* contendo estatísticas e inferências:

  > <code>prompt/ <strong>./monta</strong></code>

  3. Execute o script que sugere uma lista de dezenas a apostar no próximo concurso:

  > <code>prompt/ <strong>./scripts/sugestao.sh</strong></code>

  4. Gere os diagramas do concurso mais recente (_nossa concepção_) que sumariza estatísticas produzidas via GNU R:

  ![diagramas](https://github.com/dekassegui/db-megasena/blob/master/img/diagramas-2373.png "diagramas")

  > <code>prompt/ <strong>R/dia.R && R/plot-both.R</strong></code>

## Addendum

Assista a <a href="http://youtu.be/r2UlHOk1kh8" title="clique aqui para acessar a animação">animação das evoluções das séries temporais das frequências e latências dos números da MegaSena até o concurso 1600</a>.
