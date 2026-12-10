# Simulador de hidrogênio verde PVT–DCMD–PEM

Simulador web (HTML/JS, sem servidor) do sistema integrado da tese de doutorado
*Produção de hidrogênio verde em sistema integrado fotovoltaico-térmico, dessalinização solar com nanofluidos e eletrólise* (UPE, Engenharia de Sistemas).

- Coletores PVT resfriados por nanofluido (modelo de um diodo, Hamilton–Crosser, Brinkman)
- Destilação por membrana de contato direto (DCMD) acionada pelo mesmo circuito de nanofluido
- Eletrolisador PEM (V_rev + ativação + ôhmica + concentração, lei de Faraday)
- MPPT, conversores, BESS e cargas auxiliares, com despacho horário
- Entrada: arquivos históricos do INMET (.zip anual ou .csv), com escolha da estação
- Saídas: fluxograma animado, gráficos diários e mensais, Sankey, análise OAT e exportação CSV

Os parâmetros marcados como **prov.** são valores provisórios da literatura.

Acesse: https://h2v.pjpassos.com.br
