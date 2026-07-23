# Projeto Final – Aprendizado de Máquina: Predição de Faixa de Renda Anual (Dataset Adult)

## 1. Título e Objetivo

**Título:** Predição de Faixa de Renda Anual Utilizando Dados Censitários (Dataset Adult)

**Objetivo:** Desenvolver e avaliar modelos preditivos capazes de classificar se a renda anual de um indivíduo excede ou não o valor de 50.000 dólares. O modelo atua como uma ferramenta automatizada de segmentação de perfil socioeconômico, utilizando características demográficas, socioeconômicas e trabalhistas.

## 2. Integrantes

*   João Gustavo Costa Bittencourt Santos
*   Jeferson Gonzaga dos Santos Filho
*   Laila Maria Alves Santos

## 3. Fonte dos Dados

*   **Nome do Dataset:** Adult
*   **Fonte:** UCI Machine Learning Repository
*   **URL:** [https://archive.ics.uci.edu/dataset/2/adult](https://archive.ics.uci.edu/dataset/2/adult)

## 4. Tipo da Tarefa

*   **Classificação Binária:** O atributo-alvo (`income`) possui duas classes: `<=50K` e `>50K`.

## 5. Organização dos Arquivos

O projeto é composto por um único arquivo Jupyter Notebook (`.ipynb`) que contém todas as etapas do desenvolvimento, desde a carga e exploração dos dados até a modelagem, avaliação e discussão dos resultados.

## 6. Instruções para Abrir o Notebook no Google Colab

Para abrir e executar este notebook no Google Colab:

1.  **Acesse o Colab:** Vá para [https://colab.research.google.com/](https://colab.research.google.com/).
2.  **Abrir Notebook:** Clique em `File` (Arquivo) > `Upload notebook` (Carregar notebook).
3.  **Localize o arquivo:** Selecione o arquivo `.ipynb` deste projeto em seu computador.
4.  **Executar as Células:** Uma vez aberto, você pode executar cada célula sequencialmente clicando no botão de "Play" ao lado de cada célula, ou executar todas as células de uma vez através de `Runtime` (Ambiente de execução) > `Run all` (Executar tudo).

## 7. Modelos Utilizados

Os seguintes modelos de classificação foram implementados e avaliados:

*   **Baseline (DummyClassifier):** Estratégia de classificação trivial baseada na classe mais frequente.
*   **SGDClassifier:** Classificador linear otimizado por Gradiente Descendente Estocástico.
*   **RandomForestClassifier:** Um modelo de aprendizado baseado em árvores de decisão estruturado por meio de florestas aleatórias.

## 8. Principais Resultados

*   **Melhor Modelo:** O `RandomForestClassifier` apresentou o melhor desempenho geral, especialmente em métricas sensíveis ao desbalanceamento de classes como o F1-Score.
*   **Desempenho (resultados obtidos):
    *   **Baseline (Dummy):** Acurácia: 0.7593, Precisão: 0.0000, Revocação: 0.0000, F1-Score: 0.0000
    *   **SGDClassifier:** Acurácia: 0.8514, Precisão: 0.7308, Revocação: 0.6059, F1-Score: 0.6625
    *   **RandomForestClassifier:** Acurácia: 0.8575, Precisão: 0.7356, Revocação: 0.6371, F1-Score: 0.6828
*   **Desbalanceamento:** O dataset apresenta um desbalanceamento significativo (aprox. 75.92% `<=50K` e 24.08% `>50K`), o que exigiu o uso de validação estratificada e métricas como Precisão, Revocação e F1-Score para uma avaliação justa.
*   **Pré-processamento:** A aplicação de `StandardScaler` e `OneHotEncoder`, junto com a imputação de valores ausentes, foi crucial para o bom desempenho dos modelos, especialmente o `SGDClassifier`.

## 9. Divisão das Contribuições

*  **Observação:** As atribuições não são taxativas, apenas definimos um responsável para cada fase. Todos participaram efetivamente de todas as etapas.
  
### Fase 1: Fundação e Exploração
*   **Ação Conjunta:** Criação do repositório no GitHub e início do notebook.
*   **João Gustavo Costa Bittencourt Santos** Carregamento dos dados, Identificação (5.1), Compreensão dos Dados (5.2) e Análise Exploratória (5.3) com interpretação de figuras e tabelas.

### Fase 2: Preparação e Treinamento
*   **Jeferson Gonzaga dos Santos Filho:** Pré-processamento (5.4) com tratamento de variáveis categóricas e justificativas; Separação dos Dados (5.5) com justificação da proporção; Modelagem (5.6) com baseline, SGDClassifier e RandomForestClassifier.

### Fase 3: Avaliação e Consolidação
*   **Laila Maria Alves Santos:** Avaliação (5.7) utilizando métricas apropriadas (matriz de confusão, acurácia, precisão, revocação e F1-score); Discussão crítica do melhor modelo, limitações e erros observados; Elaboração do arquivo README.md (6.).

### Fase 4: Produção do Vídeo e Submissão
*   **Ação Conjunta:** Gravação do vídeo explicativo do projeto.
*   **Ação Conjunta:** Inserção do link do vídeo no README.md.

## 10. Vídeo de Apresentação

O vídeo com a explicação completa do projeto, incluindo a identificação dos integrantes e a justificativa das decisões técnicas, pode ser acessado no link abaixo:

* **Acesso (link para o Drive):** https://drive.google.com/file/d/1ulEaMg0BDSuIrWdwEyoPjPlYhSC3VH_y/view?usp=drive_link

## 11. Declaração de Uso de Ferramentas de Inteligência Artificial

Este projeto utilizou o modelo de linguagem **Gemini** para auxiliar no desenvolvimento e revisão do código, na elaboração das discussões críticas e na estruturação da documentação. Na etapa de compreensão e análise de dados (Seções 5.2 e 5.3), a ferramenta foi empregada especificamente para mapear funções de bibliotecas como Pandas e NumPy, ajudando o grupo a entender e selecionar quais recursos seriam mais aplicáveis para extrair a melhor análise possível do dataset. O uso da IA se estendeu como apoio às demais etapas do projeto (Seções 5.1 a 5.7), com a finalidade de otimizar o desenvolvimento e garantir a clareza das informações. Para a verificação do conteúdo, os trechos de código desenvolvidos ou otimizados com o auxílio da ferramenta foram exaustivamente testados e validados no ambiente do Google Colab pelos integrantes do grupo, e as análises teóricas foram conferidas manualmente com base nas métricas reais geradas e na bibliografia da disciplina.
