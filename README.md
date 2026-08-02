🦸 Classificador de Nível de Herói

Projeto desenvolvido como parte de um desafio da DIO (Digital Innovation One), com o objetivo de praticar conceitos fundamentais de lógica de programação utilizando Python.

📌 Sobre o projeto

O programa solicita o nome de um herói e sua quantidade de experiência, representada por XP.Com base no valor informado, o herói recebe uma classificação de nível.

Ao final, o programa exibe a seguinte mensagem:

O Herói de nome {nome} está no nível de {nível}

🏆 Classificação dos níveis

Quantidade de XP

Nível

Até 1.000

Ferro

De 1.001 até 2.000

Bronze

De 2.001 até 5.000

Prata

De 5.001 até 7.000

Ouro

De 7.001 até 8.000

Platina

De 8.001 até 9.000

Ascendente

De 9.001 até 10.000

Imortal

Acima de 10.000

Radiante

🧠 Conceitos utilizados

Variáveis

Operadores de comparação

Entrada e saída de dados

Estruturas condicionais com if, elif e else

Conversão de tipos com int()

Formatação de texto com f-strings

💻 Tecnologias

Python 3

Git

GitHub

Visual Studio Code

▶️ Como executar

Clone este repositório:

git clone https://github.com/seu-usuario/classificador-nivel-heroi.git

Acesse a pasta do projeto:

cd classificador-nivel-heroi

Execute o arquivo principal:

python main.py

📝 Código principal

nome_heroi = input("Digite o nome do herói: ")
xp = int(input("Digite a quantidade de XP do herói: "))

if xp <= 1000:
    nivel = "Ferro"
elif xp <= 2000:
    nivel = "Bronze"
elif xp <= 5000:
    nivel = "Prata"
elif xp <= 7000:
    nivel = "Ouro"
elif xp <= 8000:
    nivel = "Platina"
elif xp <= 9000:
    nivel = "Ascendente"
elif xp <= 10000:
    nivel = "Imortal"
else:
    nivel = "Radiante"

print(f"O Herói de nome {nome_heroi} está no nível de {nivel}")

📋 Exemplo de execução

Digite o nome do herói: Thor
Digite a quantidade de XP do herói: 7500

O Herói de nome Thor está no nível de Platina

📂 Estrutura do projeto

classificador-nivel-heroi/
├── main.py
└── README.md

🎯 Objetivo do desafio

Aplicar os conhecimentos adquiridos em lógica de programação para criar uma solução simples, organizada e funcional, além de publicar o projeto no GitHub para fortalecer o portfólio.

👨‍💻 Autor

Desenvolvido por Thiago Volpolini durante os estudos de programação na DIO.
