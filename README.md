# Caderno Temático Introdução à Inteligência Artificial
**Autora:** Patrícia Moreno  
**Objetivo:** Criar um miniguia para iniciantes que explique conceitos fundamentais de IA, mostre aplicações práticas e forneça prompts reutilizáveis para estudo.

## Objetivos de estudo
- Entender conceitos básicos de IA e diferenças entre aprendizado supervisionado e não supervisionado.
- Ver aplicações reais e exemplos de dados usados.
- Construir um conjunto de prompts e um glossário para revisão contínua.

## Fontes utilizadas
1.  [01-introducao-ia.pdf](https://github.com/user-attachments/files/29361103/01-introducao-ia.pdf)

2. [02-tutorial-modelos-basicos.pdf](https://github.com/user-attachments/files/29361108/02-tutorial-modelos-basicos.pdf)

3. [03-aplicacoes-ia.pdf](https://github.com/user-attachments/files/29361113/03-aplicacoes-ia.pdf)


## Resumo consolidado
  A Inteligência Artificial (IA) é o campo dedicado à criação de sistemas capazes de realizar tarefas que normalmente exigiriam inteligência humana, como sugerir emojis ou detectar fraudes. O seu motor principal é o Aprendizado de Máquina (Machine Learning), que permite aos computadores melhorar seu desempenho automaticamente através da experiência com dados. Diferencia-se a IA Tradicional (discriminativa), voltada para classificar e prever padrões existentes com base em dados estruturados, da IA Generativa, que utiliza redes neurais profundas para aprender a estrutura dos dados e criar conteúdos inéditos, como textos, imagens e músicas.
  Para que qualquer modelo de IA seja eficaz, ele depende do processo KDD (Descoberta de Conhecimento em Bases de Dados), que envolve etapas rigorosas de seleção, limpeza e pré-processamento para garantir a qualidade da informação. O aprendizado pode ocorrer de forma supervisionada, onde o algoritmo aprende com dados rotulados para realizar tarefas de classificação (atribuir categorias) ou regressão (prever valores numéricos), ou de forma não-supervisionada, na qual o sistema explora dados sem rótulos para descobrir agrupamentos naturais por meio da clusterização.
  O estado da arte atual é dominado pelo Aprendizado Profundo (Deep Learning), que utiliza redes neurais complexas inspiradas no funcionamento do cérebro humano. Arquiteturas específicas são empregadas para diferentes desafios: as redes LSTM são ideais para processar sequências e prever comportamentos em séries temporais ou domótica inteligente, enquanto os Transformers formam a base dos modelos de linguagem modernos, processando grandes volumes de texto de forma eficiente. Na área generativa, as GANs e os Modelos de Difusão revolucionaram a criação de imagens e vídeos de alta resolução.
  Na prática, a IA já transforma setores como saúde, segurança e entretenimento, permitindo diagnósticos médicos assistidos e a automação de residências. No entanto, sua implementação exige uma abordagem ética para mitigar vieses algorítmicos, riscos de desinformação (como deepfakes) e os elevados custos computacionais de treinamento. A união promissora entre a Ciência de Dados e a IA é o caminho atual para processos de tomada de decisão mais eficazes e sistemas de informação de alta qualidade.

## Glossário
1 - Inteligência Artificial (IA): É o campo de estudo dedicado à criação de máquinas e sistemas capazes de realizar tarefas que normalmente exigiriam inteligência humana.
  Exemplo prático: Sistemas que sugerem o próximo emoji em uma conversa de aplicativo de mensagens.
  Fonte: "01-introducao-ia.pdf" (p. 1) e "03-aplicacoes-ia.pdf" (p. 4).

2 - Aprendizado de Máquina (Machine Learning): É um ramo da IA focado no desenvolvimento de algoritmos que permitem aos computadores aprender com dados e melhorar seu desempenho automaticamente através da experiência.
  Exemplo prático: Algoritmos que aprendem a reconhecer padrões de comportamento de moradores para prever ações em uma casa inteligente.
  Fonte: "01-introducao-ia.pdf" (p. 1) e "03-aplicacoes-ia.pdf" (p. 24).
  
3 - Aprendizado Profundo (Deep Learning): É um subconjunto do aprendizado de máquina baseado em redes neurais artificiais complexas que conseguem processar grandes volumes de dados não estruturados para gerar resultados realistas.
  Exemplo prático: O uso de Redes Neurais Convolucionais (CNNs) para o reconhecimento automático de objetos em imagens.
  Fonte: "01-introducao-ia.pdf" (p. 1, 17) e "02-tutorial-modelos-basicos.pdf" (slide 48).
  
4 - IA Generativa: É uma vertente da IA que se concentra na criação de conteúdos inéditos, como textos, imagens e músicas, ao aprender a estrutura subjacente de grandes conjuntos de dados.
  Exemplo prático: Ferramentas como o ChatGPT para completar textos ou o DALL-E para criar arte digital original.
  Fonte: "01-introducao-ia.pdf" (p. 1, 3).

5 - Aprendizado Supervisionado: É um tipo de treinamento onde o algoritmo utiliza dados rotulados, ou seja, com respostas conhecidas, para aprender a mapear entradas para saídas específicas.
  Exemplo prático: Filtros de e-mail que aprendem a identificar o que é "spam" com base em exemplos previamente marcados.
  Fonte: "02-tutorial-modelos-basicos.pdf" (slides 35, 37, 42).

6 - Aprendizado Não-Supervisionado: É uma abordagem que trabalha com dados sem rótulos prévios, buscando descobrir padrões, relações e estruturas intrínsecas às informações de forma autônoma.
  Exemplo prático: Agrupar clientes de uma empresa em perfis de consumo similares sem que as categorias tenham sido definidas antes.
  Fonte: "02-tutorial-modelos-basicos.pdf" (slides 35, 38, 54).

7 - Classificação: É um processo de aprendizado supervisionado que atribui objetos a categorias predefinidas com base em suas características observadas.
  Exemplo prático: O diagnóstico médico assistido por computador que classifica uma imagem de raio-X como "doente" ou "saudável".
  Fonte: "02-tutorial-modelos-basicos.pdf" (slide 42) e "03-aplicacoes-ia.pdf" (p. 59, 60).

8 - Regressão: É uma técnica de aprendizado supervisionado usada para modelar a relação entre variáveis e prever valores numéricos contínuos.
  Exemplo prático: Estimar o preço futuro de um imóvel ou a cotação do dólar baseando-se em dados históricos.
  Fonte: "02-tutorial-modelos-basicos.pdf" (slides 35, 55) e "03-aplicacoes-ia.pdf" (p. 60).

9 - Clusterização (ou Agrupamento): É um método de aprendizado não-supervisionado que organiza dados em grupos (clusters) baseados em suas similaridades naturais, sem necessidade de orientação externa.
  Exemplo prático: Identificar grupos de pessoas com perfis de risco para a obesidade utilizando dados socioeconômicos e demográficos.
  Fonte: "02-tutorial-modelos-basicos.pdf" (slide 52) e "03-aplicacoes-ia.pdf" (p. 49, 54).

10 - Transformers: São arquiteturas de redes neurais que formam a base dos modelos modernos de processamento de texto, analisando sequências inteiras de uma vez por meio de mecanismos de autoatenção.
  Exemplo prático: Modelos de linguagem de grande escala, como o GPT-4, usados para tradução automática e programação assistida por IA.
  Fonte: "01-introducao-ia.pdf" (p. 7, 26, 27).

## Prompts reutilizáveis
1 - Hierarquia da IA
  Instrução: "Explique a relação e as diferenças entre Inteligência Artificial, Aprendizado de Máquina (Machine Learning), Aprendizado Profundo (Deep Learning) e IA Generativa, baseando-se na estrutura de subconjuntos apresentada no material."
  Formato de Saída: Lista hierárquica com uma breve definição para cada nível.
  Sugestão de Variação: "Destaque qual o diferencial técnico que permitiu ao Deep Learning impulsionar a IA Generativa moderna."
  
2 - Arquiteturas de IA Generativa
  Instrução: "Compare as arquiteturas GANs, VAEs, Transformers e Modelos de Difusão mencionadas nas fontes."
  Formato de Saída: Tabela comparativa contendo: Nome do Modelo, Melhor Uso (texto, imagem, etc.), uma Vantagem e uma Desvantagem.
  Sugestão de Variação: "Foque especificamente em como os Modelos de Difusão superam as GANs em termos de estabilidade e qualidade."
  
3 - Os Pilares do Aprendizado de Máquina
  Instrução: "Defina os três pilares fundamentais da mineração de dados: Classificação, Clusterização e Regressão."
  Formato de Saída: Tabela com a definição de cada pilar, se o aprendizado é supervisionado ou não, e um exemplo prático para cada um.
  Sugestão de Variação: "Explique a diferença entre Classificação e Regressão focando no tipo de dado de saída (categorias vs. valores contínuos)."
  
4 - O Processo KDD (Conhecimento em Dados)
  Instrução: "Descreva as etapas do processo KDD (Knowledge Discovery in Databases) necessárias para transformar dados brutos em conhecimento acionável."
  Formato de Saída: Checklist numerado de 1 a 5 com uma breve explicação do que ocorre em cada etapa.
  Sugestão de Variação: "Aprofunde-se na etapa de 'Pré-processamento e Limpeza', explicando por que ela é crítica para evitar modelos enviesados."

5 - Evolução Histórica e Marcos
  Instrução: "Crie uma linha do tempo dos principais marcos da IA, desde o Teste de Turing na década de 1950 até a expansão atual da IA Generativa."
  Formato de Saída: Lista cronológica com Ano, Evento/Modelo e Importância para o campo.
  Sugestão de Variação: "Explique o que foi o 'Inverno da IA' na década de 1970 e quais fatores causaram essa desaceleração."
  
6 - Desafios Éticos e Implementação
  Instrução: "Liste os principais desafios éticos e limitações técnicas da IA Generativa destacados nos documentos."
  Formato de Saída: Tópicos detalhados sobre viés, desinformação (deepfakes), custos computacionais e propriedade intelectual.
  Sugestão de Variação: "Proponha soluções práticas para mitigar o viés algorítmico durante o treinamento de modelos."
  
7 - Estudo de Caso: IA na Prática
  Instrução: "Analise a aplicação de Redes Neurais LSTM em domótica (casas inteligentes) ou o uso de algoritmos de agrupamento no estudo da obesidade."
  Formato de Saída: Resumo estruturado em: Problema Identificado, Algoritmo Utilizado, Dados Coletados e Resultado/Acurácia atingida.
  Sugestão de Variação: "Compare o desempenho estatístico da Transformada Wavelet (DWT) versus o Filtro Savitzky-Golay na predição de tendências financeiras."
  
8 - Metodologia de Desenvolvimento (Casos de Uso)
  Instrução: "Explique a metodologia proposta para a descrição de Casos de Uso (UC) no desenvolvimento de sistemas de informação que utilizam IA."
  Formato de Saída: Guia de 5 passos focando na inclusão de cenários, protótipos de tela e regras de negócio.
  Sugestão de Variação: "Apresente os itens essenciais de um checklist para verificar a qualidade da descrição de um Caso de Uso."
  
## Registro de testes de prompts 
1 - Resumo por fonte: Resuma este documento em 3 parágrafos. Em cada parágrafo destaque os 3 pontos mais importantes e termine com uma conclusão prática de 1 frase.

2 - Glossário automático: A partir das fontes carregadas, gere um glossário com 10 termos essenciais de Inteligência Artificial. Para cada termo forneça: definição em 1 frase; um exemplo prático curto; referência à fonte (nome do arquivo e página ou seção se disponível).

3 - Comparação de conceitos: Compare aprendizado supervisionado e não supervisionado em 5 bullets: definição, quando usar, vantagem principal, desvantagem principal, exemplo prático simples.

4 - Aplicações práticas: Liste 5 aplicações reais de IA mencionadas nas fontes. Para cada aplicação escreva: descrição em 1 frase; impacto prático em 1 frase; um exemplo de dado que seria usado.

5 - Checklist de aprendizado: Crie um checklist de 8 passos para um iniciante praticar os conceitos deste caderno. Cada passo deve ser uma ação prática (ex.: instalar Python, executar notebook X).

6 - Resumo consolidado final: Integre as três fontes e as notas anteriores e gere um resumo consolidado de 4 parágrafos que um iniciante possa ler para entender o essencial de Introdução à IA. Inclua ao final 3 recomendações de próximos passos de estudo.

7- Prompts reutilizáveis finais: Com base no material, gere 8 prompts reutilizáveis para revisão do tema Introdução à IA. Cada prompt deve ter instrução clara, formato de saída desejado e sugestão de variação.

## Como reproduzir
1. Abra o NotebookLM e carregue os arquivos `01-introducao-ia.pdf`, `02-tutorial-modelos-basicos.pdf`, `03-aplicacoes-ia.txt`.
2. Rode os prompts na ordem indicada no README.
3. Exporte as notas e cole no README conforme as seções acima.

