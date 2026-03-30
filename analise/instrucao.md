📌Objetivos:
Selecionar e preparar um dataset de classificação. Treinar uma Rede Neural Artificial do tipo MLP, aplicando técnicas de ajuste de hiperparâmetros e validação cruzada para otimizar o desempenho do modelo. Investigar experimentalmente como diferentes hiperparâmetros influenciam o comportamento do modelo, por meio de uma análise de sensibilidade de hiperparâmetros.
📌Equipes: esta atividade pode ser realizada em duplas ou trios.
As etapas iniciais serão realizadas em conjunto pela equipe.
A etapa de análise de sensibilidade de hiperparâmetros será individual, de modo que cada integrante analisará um hiperparâmetro diferente.
📌Etapas da Atividade
1️⃣ Escolha e validação do Dataset
Acesse o Kaggle (https://www.kaggle.com/datasets) ou o UCI Machine Learning Repository (https://archive.ics.uci.edu/ml/index.php) e escolha um dataset de classificação. Pode acessar outros repositórios.
❗Estão vedados os datasets já trabalhados em sala (Iris, Fashion MNIST, etc.) ou datasets já amplamente/excessivamente documentados (MNIST, CIFAR-10, CIFAR-100, Boston Housing Dataset, Titanic Dataset, Wine Quality Dataset, etc.)
🔎 Validação obrigatória do dataset: Antes de iniciar o pré-processamento, o dataset escolhido deve ser validado pela professora. Para isso, a equipe deve enviar ou mostrar em aula: nome do dataset, link para o dataset, número de instâncias, número de atributos, variável alvo (classe). 
⚠️Somente após essa validação o grupo poderá prosseguir com as etapas seguintes da atividade.
2️⃣ Pré-processamento do Dataset
Realize um pré-processamento adequado: remoção ou tratamento de valores ausentes; codificação de variáveis categóricas (se houver); normalização ou padronização dos dados, se necessário; separação entre conjunto de treinamento e teste.
Explique brevemente as decisões de pré-processamento adotadas.
3️⃣Busca global e sistemática de hiperparâmetros
Agora, o grupo deve ajustar os hiperparâmetros do modelo: Busque sistematicamente, com o Gridsearch e a validação cruzada, treinando o modelo para encontrar uma configuração de hiperparâmetros que produza bom desempenho no dataset escolhido.
Experimente diferentes combinações de, por exemplo, nº de neurônios das camadas intermediárias, função de ativação, otimizador, tamanho do batch, divisão dos exemplos entre treinamento e teste, algoritmo de treinamento (otimizador), tipo de validação cruzada, número de épocas, etc.
Registre: as combinações testadas, a melhor configuração encontrada, a acurácia obtida (ou F1-score, se o dataset foi excessivamente desbalanceado), os principais resultados do Grid Search.
⚠️ Mínimo de 12 combinações diferentes no Gridsearch. Essas combinações devem envolver a variação de pelo menos dois hiperparâmetros diferentes.
A meta recomendada é alcançar acurácia próxima ou superior a 90%, dependendo das características do dataset escolhido.
Utilize o grid search para experimentar diferentes combinações.


4️⃣ Análise de Sensibilidade de Hiperparâmetros (etapa individual) 
Após identificar a melhor configuração de hiperparâmetros, cada integrante da equipe deverá realizar uma análise experimental de um hiperparâmetro específico.
O procedimento consiste em: 1. Manter todos os hiperparâmetros fixos na melhor configuração encontrada. 2. Escolher um hiperparâmetro para investigar. 3. Realizar uma variação sistemática desse hiperparâmetro para observar seu impacto no desempenho do modelo.  Mínimo de 5 valores testados para o hiperparâmetro analisado.
Cada aluno deverá: executar os experimentos; registrar os resultados obtidos; comparar o desempenho entre as diferentes configurações; interpretar o impacto do hiperparâmetro analisado. 
📊 Recomenda-se produzir gráficos comparativos.
5️⃣ Análise de resultados  
Compare os resultados antes e depois do ajuste de hiperparâmetros.
Qual foi o impacto do ajuste? O modelo melhorou? Qual combinação de parâmetros teve o melhor desempenho?
Qual hiperparâmetro analisado mostrou maior impacto no desempenho? 
O modelo apresentou sinais de overfitting ou underfitting? 
Quais conclusões podem ser tiradas sobre o comportamento do modelo?
📌Entrega da Atividade
Entregar o notebook contendo:
✅ O dataset escolhido e sua justificativa.
✅ O código de pré-processamento, modelo e ajuste de hiperparâmetros.
✅ A análise de sensibilidade do hiperparâmetros escolhido.
✅ Uma breve explicação dos resultados obtidos, no próprio notebook.

⚠️IMPORTANTE: Seguindo os princípios institucionais quanto à transparência no uso da IA Generativa e respeitando o regulamento para uso acadêmico de IA disponibilizado, o notebook deverá conter, de forma clara e explícita uma seção inicial com os nomes dos integrantes da equipe e a declaração de uso de IA Generativa no trabalho (caso tenha sido utilizada), contendo no mínimo, a ferramenta utilizada, a finalidade do uso, a extensão aproximada da contribuição da IA Generativa e as medidas adotadas para validação do conteúdo.

📌Pitch da Equipe: Cada equipe deverá realizar um pitch curto apresentando os resultados do experimento, incluindo:
dataset escolhido
melhor configuração encontrada
hiperparâmetros analisados pelos integrantes
principais descobertas do grupo sobre o comportamento do modelo.