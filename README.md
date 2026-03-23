   ⚡ Calculadora de Consumo de Energia

   Sobre o projeto

A Calculadora de Consumo de Energia é um pequeno sistema desenvolvido em Python que ajuda o usuário a estimar quanto um aparelho elétrico consome de energia por mês.

O programa solicita algumas informações simples, como:

Nome do aparelho 🔌
Potência em watts (W) ⚡
Tempo médio de uso diário em horas ⏱️

Com esses dados, o sistema calcula o consumo mensal em kWh e apresenta o resultado na tela.

Linguagem utilizada
Python 

🧮 Fórmula utilizada

O cálculo do consumo mensal é feito com a seguinte fórmula:

consumoMensal = (potencia × horasDia × 30) / 1000

Onde:

potencia = potência do aparelho em watts
horasDia = tempo médio de uso diário
30 = número médio de dias no mês
1000 = conversão de watts para quilowatts (kW)

O resultado é apresentado em kWh/mês (quilowatt-hora por mês).

Como executar o programa
Baixe ou clone este repositório.
Acesse a pasta do projeto no terminal.
Execute o programa com o comando:

python app.py

Informe os dados solicitados pelo sistema.
💻 Exemplo de execução

Digite o nome do aparelho: Geladeira
Digite a potência do aparelho em watts (W): 150
Digite o tempo médio de uso por dia (em horas): 10

Resultado:

Aparelho: Geladeira
Consumo estimado: 45 kWh/mês


![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python) ![GitHub](https://img.shields.io/badge/GitHub-181717?logo=github&logoColor=white)  ![Energia](https://img.shields.io/badge/Energia-⚡-yellow)