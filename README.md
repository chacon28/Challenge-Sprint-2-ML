# KATU Fleet Intelligence — EDA de Telemetria

Entregável **"Dados e análise exploratória (EDA)"** do AI Challenge FIAP × Sem Parar Empresas.

O notebook analisa dados **reais** de telemetria coletados de um carro com um leitor OBD-II (ELM327), em 5 viagens,
como base para a **Calculadora de Redução de Custos de Frota** da KATU.

## Estrutura

```
├── eda_telemetria_katu.ipynb          # notebook com EDA, limpeza e insights (já executado)
├── data/
│   ├── KATU_telemetria_5_coletas.csv  # dados brutos (formato longo, 44.199 leituras, 71 sensores)
│   └── telemetria_limpa.csv           # base limpa gerada pelo notebook (1 linha por segundo)
└── requirements.txt
```

## Como rodar

```bash
pip install -r requirements.txt
jupyter notebook eda_telemetria_katu.ipynb
```

## Principais achados

- **Leitor travado na viagem 5:** aos 118 s as leituras congelaram e o app "calculou" 12,7 L gastos e 1,3 km que não existiram.
  A viagem foi cortada nesse ponto, e o caso virou requisito de produto (validação automática de leitura travada).
- **Marcha lenta:** quase **1 em cada 3 litros (29%)** foi gasto com o carro parado e o motor ligado.
- **Estilo de direção pesa mais que a velocidade:** acelerador e fluxo de ar têm correlação de 0,82 e 0,96 com o consumo;
  a velocidade, só 0,36.
- **Trânsito "anda e para"** rende ~5 km/L, contra ~18 km/L acima de 40 km/h.
- **Preço fixo de R$ 4,00/L no app:** confirma que o preço real precisa vir do motorista no abastecimento.

## Limitações

Depois da limpeza, são 5 viagens curtas (~4,7 km, ~23 min) de um único carro. Os resultados mostram o método,
não conclusões sobre uma frota. Próximo passo: mais coletas e uso da base pública VED (Vehicle Energy Dataset).
