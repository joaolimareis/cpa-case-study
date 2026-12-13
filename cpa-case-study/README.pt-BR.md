# Sistema de Avaliação Institucional (CPA): estudo de caso

> 🇺🇸 [Read in English](README.md)

> O código-fonte e os dados pertencem à instituição e são privados. Este repositório documenta o problema, a arquitetura e as decisões de engenharia. As imagens estão com valores, nomes de cursos e marca ocultados.

**Contexto:** a FAAMA, instituição de ensino superior, aplica todo semestre a autoavaliação institucional (CPA). Os alunos avaliam cursos, professores e infraestrutura. Os resultados apoiam decisões da gestão e a avaliação do MEC.

**Meu papel:** projetei e construí o sistema de ponta a ponta: ingestão, regras de qualidade de dados, estatística, painéis, aplicação web, testes e deploy.

**Stack:** Python · Pandas · SQL Server · Streamlit · Power BI · Docker · pytest

---

## O problema

- As respostas vêm do ERP acadêmico TOTVS RM, pela API REST.
- Os dados brutos tinham **avaliações inválidas**: professores de semestres anteriores, respostas duplicadas e questões aplicadas por engano. Relatórios sobre o dado bruto distorciam os resultados.
- Era preciso comparar a participação de turmas de tamanhos muito diferentes. Uma turma com 3 de 3 respondendo não é "melhor" que uma com 40 de 44.
- Os resultados precisavam ser compartilhados com públicos diferentes, incluindo uma versão **anonimizada** para avaliação externa.

## Arquitetura

![Fluxo de dados](assets/arquitetura.png)

1. **Ingestão (Python):** extração paginada da API REST do TOTVS RM.
2. **Qualidade de dados (SQL + Pandas):** regras que descartam avaliações inválidas e apontam erros na publicação das provas.
3. **Armazenamento e métricas (SQL Server):** dados validados, participação por curso e turma.
4. **Entrega:** dois painéis em Power BI, aplicação web em Streamlit com acesso por perfil e relatórios em Excel e PDF.

## Decisões principais

| Decisão | Por quê |
| --- | --- |
| Regras de qualidade antes de qualquer métrica | O maior valor estava em tornar o dado de origem confiável, não nos gráficos |
| Intervalo de Wilson no ranking de participação | Compara turmas pequenas e grandes de forma justa, considerando a incerteza |
| Testes que recalculam cada indicador de forma independente (pytest) | Todo número mostrado à gestão é conferido por um cálculo separado |
| Painel anonimizado como entrega separada | Permite compartilhar resultados sem expor alunos ou professores |
| Acesso por perfil, bcrypt, log de acessos, HTTPS | Os dados são sigilosos pela própria natureza da avaliação |

## Resultados

- **Mais de 10 mil respostas** processadas, de 400 a 700 alunos em 6 cursos
- Avaliações inválidas removidas automaticamente a cada semestre, sem limpeza manual
- **37 testes automatizados** (pytest) cobrindo tratamento dos dados, indicadores, autenticação e moderação de comentários, rodando a cada push
- Painel de participação usado pelos coordenadores para acompanhar turmas abaixo da meta de 60%

![Painel de participação, valores ocultados](assets/painel-participacao.png)

## O que aprendi

- Em análise de dados, a qualidade do dado é o produto. Um painel só é tão bom quanto a sua origem.
- Estatística importa até em métricas simples: um ranking sem incerteza pode ser injusto.
- Testar métricas como se testa código (recálculo independente) gera confiança na gestão.

## Autor

**João Victor Reis de Lima** · [LinkedIn](https://www.linkedin.com/in/joaolimareis) · [GitHub](https://github.com/joaolimareis)
