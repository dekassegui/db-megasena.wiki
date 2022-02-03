# Dependências

Neste projeto usam-se vários softwares, todos gratuitos e de código aberto, disponíveis nos repositórios das principais distribuições Linux, sendo apenas necessário compilar as extensões do SQLite essenciais para a completa funcionalidade do projeto.

Observação: Graças a atualizações recentes do SQLite, tornou-se desnecessário compilar as extensões carregáveis e também porque há disponibilidade delas nos repositórios Linux.

## Softwares utilizados

**libxml2-utils** é o pacote que contém o aplicativo **xmllint** responsável pela análise e extração de dados de documento HTML.

**xsltproc** é o pacote que contém o aplicativo **xsltproc** responsável pela transformação de dados de documento XML.

**wget** é o software para download do arquivo compactado que contém o documento HTML da série temporal de todos os concursos da Mega-Sena baixado frequentemente, portanto requer utilização sofisticada visando reduzir consumo de banda e processamento.

**unzip** é o software de compactação/descompactação do arquivo baixado que é descompactado, substituindo o arquivo HTML pré-existente conforme sua data de criação.

**sqlite3** é o software de banco de dados resultantes da transformação dos dados extraídos do arquivo HTML em registros de tabelas SQL.

**sqlite3-pcre** é a a extensão carregável que implementa Perl Compatible Regular Expression, aka PCRE, para pesquisas sofisticadas no DB.

**libsqlite3-dev** é a biblioteca de desenvolvimento do SQLite na mesma versão do software previamente citado, com a qual construiremos a extensão que aumenta a funcionalidade do SQLite com funções SQL de interesse particular ao projeto.

**libpcre3-dev** é a biblioteca de desenvolvimento do PCRE, que torna possível o uso de expressões regulares na extensão.

**libssl-dev** é a biblioteca de desenvolvimento do SSL, que torna possível o uso de funções criptográficas.

**libglib2.0-dev** é a biblioteca de desenvolvimento do GNU C Library (<strong>glibc</strong>), que torna possível o uso de funções de suporte a caracteres Unicode.

**gcc** é o compilador C da GNU, para construção da extensão SQLite. O comando de compilação da extensão está encapsulado num script disponível no subdiretório <em><strong>sqlite</strong></em>.

**make** é o utilitário que controla a compilação de executáveis e extensões.

**r-base** é o pacote de instalação básica do <em><strong>GNU R Statistical Computation and Graphics System</strong></em> (aka <strong>R</strong>) em cujo ambiente serão computadas estatísticas e gráficos dos dados.

**r-cran-rsqlite** é o driver para interface do <em><strong>R</strong></em> com o SQLite visando acesso aos dados tabelados dos concursos da MegaSena.

**r-cran-vcd** é o pacote para visualização de dados categóricos,implementando teste de aderência para distribuições discretas.

**r-cran-rcmdrmisc** é o pacote para gerenciamento e geração de gráficos do Rcmdr, implementando plotagem de funções de distribuição discreta.

**imagemagick** é o pacote que contém a suíte de softwares para criar, editar e compor imagens bitmap, entre eles o <em>convert</em>, com o qual transformamos imagens geradas pelo **R**.

**pngcrush** é um software para otimização de arquivos <em>PNG</em> reduzindo o fluxo de dados na renderização de imagens geradas pelo **R**.

**tidy** é software consagrado para reparar documentos (x)html tornando-os válidos no padrão HTML da W3C, assim possibilitando extração de dados neles contidos via XSL.

**xidel** é aplicativo para baixar e extrair dados de documentos <em>HTML/XML</em>, assim como <em>APIs JSON</em>, disponível em <a href="https://www.videlibri.de/xidel.html">Website do XIDEL</a>.

## Montagem do projeto

  1. Baixe os arquivos desse projeto:

  <code>prompt/ <strong>git clone</strong> https://github.com/dekassegui/db-megasena.git</code>

  2. Instale as dependências:

  <code>prompt/db-megasena/ <strong>sudo apt-get install</strong>
  libxml2-utils xsltproc wget unzip sqlite3 sqlite3-pcre libsqlite3-dev libpcre3-dev
  libssl-dev libglib2.0-dev gcc make r-base r-cran-rsqlite r-cran-vcd
  r-cran-rcmdrmisc imagemagick pngcrush tidy</code>

***
   A partir da atualização de **20 de janeiro de 2022**:

  <code>prompt/db-megasena/ <strong>sudo apt-get install</strong> wget unzip sqlite3 sqlite3-pcre r-base r-cran-rsqlite r-cran-vcd r-cran-rcmdrmisc imagemagick pngcrush</code>

   **Importante**: Instale o **xidel** do <a href="https://www.videlibri.de/xidel.html">Website do **XIDEL**</a>.

***
   A partir da atualização de **02 de fevereiro de 2022**:

  <code>prompt/db-megasena/ <strong>sudo apt-get install</strong> unzip sqlite3 sqlite3-pcre r-base r-cran-rsqlite r-cran-vcd r-cran-rcmdrmisc imagemagick pngcrush</code>

   **Importante**: Instale o **xidel** do <a href="https://www.videlibri.de/xidel.html">Website do **XIDEL**</a>.

***


  3. Compile as extensões do SQLite: (_passo desnecessário nas versões mais recentes_)

  <code>prompt/db-megasena/sqlite/ <strong>make</strong></code>
