# AI Market Risk Mentor (NotebookLM)

## Sobre o Projeto
Este repositório documenta a criação de um mentor particular baseando em Inteligência Artificial (utilizando o Google NotebookLM) focado em **Riscos de Mercado e Tesouraria Institucional**. 

Sendo este o meu primeiro contato aprofundado com as rotinas de uma tesouraria bancária, o objetivo deste projeto foi estruturar uma base de conhecimento confiável para acelerar a minha curva de aprendizado prático em métricas regulatórias, precificação de ativos e gestão de portfólio, unindo as regras de negócio com as minhas habilidades em tecnologia (Python/SQL).

##  Base de Conhecimento (Fontes de Dados)
Para evitar alucinações da IA e garantir o rigor institucional, o modelo foi alimentado exclusivamente com fontes primárias e literaturas consagradas do mercado financeiro brasileiro e global:

* **Regulação e Compliance:** `Trading Book vs. Banking Book` (Diretrizes de alocação de capital).
* **Dinâmica de Preços:** `MaM.pdf` (Marcação a Mercado - ANBIMA) e `research-curvadejuros.pdf` (Dinâmica da curva DI).
* **Derivativos:** `Livro-TOPDerivativos.pdf` (Comportamento de Opções, Futuros e cálculo de Gregas/Sensibilidades).
* **Infraestrutura Local:** `GUIA_POR_DENTRO_DA_B3` (Manuais de Risco, Sistema CORE e Chamadas de Margem da bolsa brasileira).

##  Engenharia de Prompts 
Para que a IA atuasse como um "Gestor Sênior" treinando um estagiário de dados, desenvolvi uma estrutura de *System Instructions* focada em aplicação prática e tradução lógica.

### Prompt Mestre (Setup)
> "Aja como um Gestor Sênior de Riscos de Mercado de uma tesouraria bancária. Eu sou o seu novo estagiário. Meu perfil é híbrido: tenho forte base em programação (Python/SQL) e estou me aprofundando nas regras de negócio financeiras. Seu objetivo é me treinar utilizando EXCLUSIVAMENTE os documentos fornecidos nesta base de conhecimento. Para cada pergunta, responda com: 1. Regra de Negócio (citando a fonte), 2. Aplicação Prática (Mini Case) e 3. Tradução Lógica (Como transformar essa regra em scripts Python/SQL ou Excel)."

### Prompts Situacionais (Exemplos de Uso)
* **Cálculo de VaR:** "Descreva o passo a passo matemático para calcular o VaR Histórico e liste quais colunas de dados eu precisaria ter em um DataFrame no Python para fazer esse cálculo rodar."
* **Marcação a Mercado:** "Como o fechamento da taxa Selic impacta a MtM de um título pré-fixado no Trading Book? Crie um exercício matemático simples com números fictícios para eu calcular o PnL diário."

##  Próximos Passos (Roadmap de Estudos)
A evolução deste repositório acompanhará o meu desenvolvimento prático na área. Os próximos artefatos a serem incluídos são:
- [ ] Planilha de validação manual de Marcação a Mercado (MtM) e PnL.
- [ ] Script em Python consumindo a API do Banco Central (SGS) para extração da série histórica da curva de juros.
- [ ] Modelo automatizado em Python/Pandas para cálculo do VaR (Value at Risk) Histórico de uma carteira hipotética.

---
*Desenvolvido por Gabriel William durante a preparação prática para atuação em Riscos de Mercado.*
