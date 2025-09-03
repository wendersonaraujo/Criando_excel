# 📊 Conversor de Arquivo TXT para Excel

Este projeto é um script em **Python** que lê um arquivo de texto (`gastos.txt`) e converte seus dados em uma planilha Excel (`gastos.xlsx`), utilizando a biblioteca **openpyxl**.

---

## 📌 Sobre o código
O código lê um arquivo de texto chamado **`gastos.txt`**, onde cada linha contém informações separadas por vírgula (por exemplo: `Aluguel,1200`).  
Ele organiza esses dados em listas e depois utiliza a biblioteca **openpyxl** para criar uma planilha Excel (`gastos.xlsx`).  

Cada linha do arquivo de texto vira uma linha da planilha, com as informações distribuídas em colunas.  

👉 Ou seja, ele serve para **converter dados de texto em um arquivo Excel**, facilitando a visualização, organização e análise desses dados.

---

## 🚀 Funcionalidades
- Lê os dados de um arquivo `.txt`.
- Converte os dados em lista organizada.
- Gera automaticamente um arquivo `.xlsx` com os dados estruturados em linhas e colunas.

---

## 📂 Estrutura esperada do arquivo de entrada
O arquivo `gastos.txt` deve conter os dados separados por vírgulas, por exemplo:

Aluguel,1200
Luz,250
Água,100
Internet,150

yaml
Copiar código

---

## 📦 Requisitos
- Python 3.10+ (testado em Python 3.12)
- Biblioteca `openpyxl`

Para instalar a dependência:
```bash
pip install openpyxl
▶️ Como executar
Coloque o arquivo gastos.txt na mesma pasta do script.

Execute o script com:

bash
Copiar código
python Atoma12.py
Será gerado um arquivo gastos.xlsx na mesma pasta, contendo os dados organizados.

📌 Exemplo de saída no Excel
Despesa	Valor
Aluguel	1200
Luz	250
Água	100
Internet	150
