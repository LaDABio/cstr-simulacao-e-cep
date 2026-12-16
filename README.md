# cstr-simulacao-e-cep
Simulação dinâmica de um reator CSTR com duas malhas PI e análise por cartas de controle (I-MR, EWMA e CUSUM) para detecção de falhas.

=====================================================================
SIMULACAO DE UM CSTR E CONTROLE ESTATISTICO DE PROCESSO (CEP)
=====================================================================

Este repositorio contem dois notebooks Jupyter que trabalham em sequencia:

  1) Simulacao_CSTR.ipynb  -> simula um reator CSTR (tanque agitado com
                                 escoamento continuo) com duas malhas PI,
                                 ruido, falhas e cenarios, e salva os dados
                                 em planilhas Excel.
  2) CEP_CSTR.ipynb        -> le essas planilhas e aplica cartas de
                                 controle (I-MR, EWMA e CUSUM), calcula
                                 Cp/Cpk e mede o atraso de deteccao de cada
                                 carta para cada falha.

O notebook 1 DEVE ser executado antes do notebook 2.


---------------------------------------------------------------------
1. REQUISITOS
---------------------------------------------------------------------

- Python 3.10 ou superior (https://www.python.org/downloads/)
- Cerca de 1 GB de memoria RAM livre (veja a secao "Observacoes")
- Os pacotes listados em requirements.txt


---------------------------------------------------------------------
2. INSTALACAO DOS PACOTES
---------------------------------------------------------------------

Abra um terminal (Prompt de Comando/PowerShell no Windows, Terminal no
macOS/Linux) na pasta do projeto e rode:

  (Opcional, recomendado) criar um ambiente virtual isolado:

    Windows:
        python -m venv venv
        venv\Scripts\activate

    macOS / Linux:
        python3 -m venv venv
        source venv/bin/activate

  Instalar os pacotes:

        pip install -r requirements.txt

  (No macOS/Linux, se "pip" nao for encontrado, use "pip3" no lugar.)


---------------------------------------------------------------------
3. COMO EXECUTAR
---------------------------------------------------------------------

1. Coloque os dois notebooks na MESMA pasta e abra o terminal nela.
2. Inicie o Jupyter:

        jupyter notebook

   (Tambem funciona abrindo os .ipynb no VS Code, JupyterLab, etc.)
3. Abra Simulacao_CSTR.ipynb e execute todas as celulas
   (menu Run > Run All Cells). Aguarde terminar.
4. Abra CEP_CSTR.ipynb e execute todas as celulas do mesmo modo.

As pastas de saida sao criadas automaticamente. Nao e preciso cria-las
manualmente. Se o CEP for executado antes da simulacao, o notebook
mostra uma mensagem de erro explicando que a simulacao precisa rodar
primeiro.

Estrutura gerada apos rodar os dois notebooks:

  2_RESULTADOS_CSTR/                      (gerada pela simulacao)
    simulacao_cstr.xlsx                   Caso base + 7 cenarios (1 aba cada)
    simulacao_cstr_energia_ativacao.xlsx  Variacoes de E/R, malha Ca on/off
    deslocamento_medio_perturbacoes.xlsx  Deslocamento medio por perturbacao
    validacao_simulacao.xlsx              Tabela nominal x simulado
    1_SIMULACAO_GRAFICOS/                 Figuras da simulacao

  3_RESULTADOS_CEP/                       (gerada pelo CEP)
    1_GRAFICOS_BASE/                      Cartas do caso base e testes de
                                          sensibilidade (EWMA e CUSUM)
    2_GRAFICOS_CENARIOS/                  Uma matriz de cartas por cenario
    3_GRAFICOS_ENERGIA_ATIVACAO/          EWMA de Ca para cada E/R
    4_DETECCAO_FA/                        Deteccao pela vazao manipulada Fa
    energia_ativacao_Ca.xlsx              Atrasos de deteccao em Ca


---------------------------------------------------------------------
4. COMO O CODIGO FUNCIONA
---------------------------------------------------------------------

4.1 Simulacao_CSTR.ipynb
---------------------------
Simula, minuto a minuto (350 minutos), um reator CSTR com reacao
exotermica de primeira ordem em A. O modelo (equacoes diferenciais de
balanco de massa e de energia) e resolvido com scipy (solve_ivp, metodo
LSODA). Os parametros fisicos vem da Tabela A1 do artigo de Yoon e
MacGregor (2001).

  - Duas malhas de controle PI independentes:
      Malha 1: mede a temperatura T e manipula a vazao de agua de
               resfriamento Fc.
      Malha 2: mede a concentracao Ca e manipula a vazao da corrente
               pura de A (Fa).
  - Disturbios medidos (T0, Tc, Caa, Cas, Fs) e nao medidos (a1 =
    cinetica, a2 = troca termica) sao gerados como ruido AR(1) em torno
    do valor nominal. Sobre as saidas e adicionado ruido de sensor.
    A semente aleatoria e fixa (SEMENTE = 42), entao os resultados sao
    reprodutiveis.
  - Painel de Controle (secao 1): concentra a semente, as pastas de
    saida, as falhas do caso base e os cenarios.
  - Caso base: degrau de +4 K em T0 (100-140 min) e degrau de -0,15
    m3/min em Fs (220-260 min).
  - Cenarios extras (uma falha cada): T0_degrau, Fs_degrau, Tc_degrau,
    Caa_degrau, fouling_rampa (incrustacao gradual), cinetica_degrau e
    vies_sensorT (sensor de temperatura descalibrado).
  - Secao 2: calcula o deslocamento medio de T, Ca e Fc durante cada
    perturbacao, em unidades da variavel e em desvios-padrao da Fase I.
  - Secao 3: validacao do modelo contra a Figura 7 do artigo (so malha
    de T ativa, vies de +1 K no sensor, phi do artigo).
  - Secao 4: teste de sensibilidade a energia de ativacao (E/R x 1; 1,5;
    2 e 3), com as duas malhas ativas ("on") e so a malha de T ("off").

4.2 CEP_CSTR.ipynb
---------------------
Le as planilhas geradas pela simulacao e aplica tres cartas de controle:

  - Carta I-MR (Shewhart): limites em media +/- 3 sigma, com sigma
    estimado pela amplitude movel media (MR/d2, d2 = 1,128). A carta MR
    usa o limite superior D4 x MR media.
  - Carta EWMA: media movel exponencialmente ponderada, com limites que
    variam no tempo. Padrao: lambda = 0,2 e L = 3. Sensivel a desvios
    pequenos e persistentes.
  - Carta CUSUM: soma cumulativa unilateral (C+ e C-), com
    reinicializacao apos alarme. Padrao: k = 0,5 sigma e H = 5 sigma.

Funcionamento:
  - Fase I (0 a 89 min, sem falha) e a janela de referencia: dela saem a
    media e o sigma usados para fixar os limites de controle.
  - Fase II: os limites da Fase I sao aplicados a serie inteira.
  - O Painel de Controle (secao 2) concentra fases, janelas de falha,
    limites de especificacao, variaveis monitoradas e os parametros
    lambda, L, k e H.
  - Calcula o atraso de deteccao (minutos entre o inicio da falha e o
    primeiro alarme) de cada carta e para cada falha conhecida.
  - Calcula Cp e Cpk por fase para T, Ca e Fc.
  - Gera, para o caso base e para cada cenario, uma matriz comparativa
    (variaveis x cartas), alem das cartas individuais.
  - Testa varios valores de lambda (EWMA) e de pares (k, H) (CUSUM).
  - Avalia a deteccao de falhas por Ca para diferentes energias de
    ativacao e pela variavel manipulada Fa (quando as duas malhas
    ativas escondem a falha em Ca).

Para mudar os parametros das cartas, edite apenas os paineis de
controle no inicio de cada notebook.


---------------------------------------------------------------------
5. OBSERVACOES
---------------------------------------------------------------------

- Tempo de execucao: a simulacao leva alguns minutos, principalmente
  pelas figuras de alta resolucao e pelas 64 simulacoes da energia de
  ativacao. O CEP tambem leva alguns minutos.
- Figuras em 1000 dpi: varias figuras sao salvas com dpi=1000 e ocupam
  muita memoria RAM ao serem geradas. Em computadores com pouca memoria,
  reduza o valor de "dpi=1000" para 300 nas chamadas fig.savefig.
- Se o Excel estiver com algum .xlsx de saida aberto (principalmente no
  Windows), feche-o antes de rodar de novo, pois o arquivo fica
  bloqueado e nao pode ser sobrescrito.
- Execute sempre as celulas em ordem, de cima para baixo. Cada celula
  depende das anteriores.
- Os caminhos das pastas sao relativos a pasta onde o notebook e
  executado. Rode os dois notebooks a partir da mesma pasta.
