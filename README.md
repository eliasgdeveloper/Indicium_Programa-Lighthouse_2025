# BanVic - Projeto de Analytics

## Bootcamp Análise de Dados - Projeto Completo

Este projeto simula uma análise de dados real para o Banco Vitória S.A. (BanVic), demonstrando como dados podem gerar valor estratégico para uma instituição financeira.

## Objetivo

Convencer a diretoria do BanVic, especialmente a Diretora Comercial Camila Diniz, sobre o valor dos dados para tomada de decisão estratégica através de um projeto piloto de analytics.

## Estrutura do Projeto

```
BanVic Analytics
├── analise_banvic.ipynb          # Notebook principal com todas as análises
├── Relatorio_BanVic_Analytics.pdf # Relatório executivo em PDF
├── gerar_relatorio_pdf.py        # Script para gerar relatório
├── README.md                     # Este arquivo
└── Dados CSV:
    ├── agencias.csv
    ├── clientes.csv  
    ├── colaboradores.csv
    ├── colaborador_agencia.csv
    ├── contas.csv
    ├── propostas_credito.csv
    └── transacoes.csv
```

## Principais Descobertas

### Performance das Agências
- **Agência Digital** lidera com **51% de todas as transações** dos últimos 6 meses
- **Diferença extrema** entre melhor e pior agência: **6.797% mais transações**
- **9 das 10 agências** estão abaixo da média de performance

### Padrões Temporais
- **Quinta-feira** é o dia mais movimentado (19,6% acima da média)
- **Dezembro** é o mês de maior movimento (410% mais que fevereiro)
- **Não há diferença estatisticamente significativa** entre meses pares e ímpares

### Comportamento Transacional
- **Compras no crédito**: 34,7% das transações
- **PIX**: já representa 25,4% do volume transacional
- **Canal digital**: 46,1% vs **Canal físico**: 53,9%

## KPIs Principais

| Métrica | Valor |
|---------|-------|
| **Total de Transações** | 71.999 |
| **Clientes Ativos** | 999 |
| **Volume Movimentado** | R$ 25.705.454,40 |
| **Agências** | 10 |
| **Transações/Dia** | 15 |
| **Transações/Cliente** | 72,1 |

## Ranking das Agências (Últimos 6 meses)

### TOP 3 MELHORES
1. **Agência Digital**: 9.173 transações
2. **Agência Matriz**: 1.468 transações
3. **Agência Tatuapé**: 1.386 transações

### TOP 3 PIORES
8. **Agência Jardins**: 736 transações
9. **Agência Florianópolis**: 708 transações
10. **Agência Recife**: 133 transações

## Recomendações Estratégicas

### Para Camila Diniz (Diretora Comercial)
- Implementar plano de melhoria para agências sub-performantes
- Replicar modelo de sucesso da Agência Digital
- Otimizar campanhas para quintas-feiras
- Estratégias específicas para dezembro

### Para André Tech (Diretor de Tecnologia)
- Implementar Data Warehouse com dimensão de datas
- Criar dashboards automatizados
- Desenvolver modelos preditivos
- Integrar dados externos

### Para Sofia Oliveira (CEO)
- Investir na expansão do modelo digital
- Reavaliar estratégia de agências físicas
- Aprovar expansão da equipe de analytics
- Implementar ferramentas de BI

## Ferramentas Utilizadas

- **Python** - Análise de dados
- **Pandas** - Manipulação de dados
- **Plotly** - Visualizações interativas
- **Jupyter Notebook** - Ambiente de desenvolvimento
- **FPDF** - Geração de relatórios PDF

## Próximos Passos

1. **Análises Adicionais**
   - Integração com taxa de câmbio
   - Análise de inadimplência por agência
   - Customer lifetime value
   - Análise de churn

2. **Dados Externos**
   - Taxa SELIC
   - Índices econômicos regionais
   - Dados demográficos IBGE
   - Calendário de feriados

3. **Ferramentas BI**
   - Power BI ou Metabase
   - Data Warehouse em nuvem
   - Machine Learning para análises preditivas

## Valor Demonstrado

Esta análise piloto prova que os dados do BanVic são um **ATIVO ESTRATÉGICO** capaz de:

- **Aumentar receita** através de otimização de agências
- **Reduzir custos** com melhor alocação de recursos
- **Melhorar experiência** do cliente
- **Criar vantagem competitiva** baseada em dados

## Como Executar

1. **Instalar dependências**:
   ```bash
   pip install pandas numpy matplotlib seaborn plotly jupyter fpdf2
   ```

2. **Executar notebook**:
   ```bash
   jupyter notebook analise_banvic.ipynb
   ```

---


