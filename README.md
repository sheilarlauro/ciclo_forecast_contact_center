# ciclo_forecast_contact_center

Ciclo de forecast de um contact center em 8 etapas (dados simulados)

## Objetivo

Praticar o ciclo de forecast de ponta a ponta: usar 2024 e 2025 como histórico, prever 2026 e medir a acuracidade contra o realizado de 2026.

## Sobre os dados

Dados **simulados**, gerados com apoio de IA a partir de requisitos que defini, para o atendimento telefônico de um e-commerce. Não representam nenhuma empresa ou cliente real.

| Arquivo (pasta `bases/`) | Conteúdo |
| --- | --- |
| `base_intradiaria_36meses_2024_2026.csv` | Visão diária: chamadas recebidas, atendidas e TMO (1.096 dias) |
| `base_intrahora_36meses_2024_2026.csv` | Intervalos de 30 minutos (52.608 linhas) |
| `registro_eventos_2024_2026.csv` | Campanhas, incidentes e mudanças |
| `feriados_2024_2026.csv` | Feriados e datas especiais |
| `pedidos_mensais_2024_2026.csv` | Pedidos realizados e planejados (direcionador de negócio) |

## Regras da medição

- A previsão é feita como se estivéssemos em dezembro de 2025
- O realizado de 2026 é usado apenas na medição de acuracidade

## Etapas

- [ ] 1. Coleta e higienização de dados históricos
- [ ] 2. Definição do horizonte e da granularidade
- [ ] 3. Análise de padrões e decomposição da série temporal
- [ ] 4. Escolha do modelo e projeção de volume (top-down x bottom-up)
- [ ] 5. Previsão do TMO
- [ ] 6. Fatores de negócio e ajustes
- [ ] 7. Distribuição intradiária (curva de chegada por intervalo)
- [ ] 8. Medição de acuracidade e retroalimentação
