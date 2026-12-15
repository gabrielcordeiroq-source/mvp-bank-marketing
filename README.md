# MVP — Análise Exploratória e Pré-processamento: Bank Marketing

Trabalho de MVP da pós-graduação em Ciência de Dados e Analytics (PUC-Rio Digital), Sprint de Análise de Dados e Boas Práticas.

## Objetivo

Um banco português fez campanhas de telemarketing entre maio de 2008 e novembro de 2010 para vender um depósito a prazo, e só 11,7% dos clientes contatados assinaram. O trabalho descreve quais características do cliente e do histórico de contato estão associadas à assinatura e prepara os dados para uma futura classificação binária do alvo `y`. Nenhum modelo é treinado.

## Base de dados

- **Conjunto:** Bank Marketing, UCI Machine Learning Repository, conjunto 222, versão `bank-full` (45.211 linhas, 16 variáveis e o alvo `y`).
- **Página original:** https://archive.ics.uci.edu/dataset/222/bank+marketing
- **Licença:** Creative Commons Attribution 4.0 (CC BY 4.0).
- **Unidade de observação:** cada linha é um cliente abordado em uma campanha, com seu perfil, o último contato da campanha e o histórico de campanhas anteriores.
- **Cópia usada:** os arquivos deste repositório são cópias sem alteração dos arquivos da UCI. O notebook confere o SHA-256 do `bank-full.csv` (`d1513ec63b385506f7cfce9f2c5caa9fe99e7ba4e8c3fa264b3aaf0f849ed32d`) e as dimensões ao carregar.

**Como citar**

- Moro, S., Rita, P. e Cortez, P. (2014). *Bank Marketing* [conjunto de dados]. UCI Machine Learning Repository. https://doi.org/10.24432/C5K306
- Moro, S., Cortez, P. e Rita, P. (2014). A data-driven approach to predict the success of bank telemarketing. *Decision Support Systems*, 62, 22–31. https://doi.org/10.1016/j.dss.2014.03.001

## Estrutura do repositório

| Arquivo | Conteúdo |
|---|---|
| `README.md` | Este arquivo |
| `MVP_Bank_Marketing.ipynb` | Notebook do trabalho, com código, resultados e interpretações |
| `bank-full.csv` | Dados usados (separador `;`, 45.211 linhas × 17 colunas) |
| `bank-names.txt` | Documentação original da versão `bank-full` |
| `bank-additional-names.txt` | Documentação da versão `bank-additional`, com o aviso sobre a variável `duration` |

## Como executar

1. Abra o notebook no Google Colab: https://colab.research.google.com/drive/1ucumpJjVvwqdmOk76xUMK5E7uQTOd--M?usp=sharing
   A versão deste repositório também abre direto no Colab:
   https://colab.research.google.com/github/gabrielcordeiroq-source/mvp-bank-marketing/blob/main/MVP_Bank_Marketing.ipynb
2. Use **Ambiente de execução > Executar tudo**.

Não é preciso login, arquivo local nem instalação: o notebook lê o `bank-full.csv` deste repositório pelo endereço público
https://raw.githubusercontent.com/gabrielcordeiroq-source/mvp-bank-marketing/main/bank-full.csv
e para com uma mensagem de erro se o arquivo for diferente da versão documentada.

## Dependências

Python 3 com as bibliotecas abaixo, todas já instaladas no Colab. O notebook imprime as versões na seção 3; a execução registrada usou:

| Biblioteca | Versão |
|---|---|
| Python | 3.13 |
| pandas | 2.2.3 |
| numpy | 2.0.2 |
| matplotlib | 3.10.0 |
| scikit-learn | 1.6.1 |

A única operação aleatória é a divisão treino/teste, com semente fixa `SEMENTE = 42`.

## Hipóteses e principais achados

- **H1:** clientes cuja campanha anterior terminou em sucesso assinam mais. **Compatível com os dados:** 64,7% de assinatura entre esses clientes, contra 12,6% após fracasso e 9,2% entre os nunca contatados. O grupo é pequeno (3,3% da base).
- **H2:** a taxa de assinatura cai com o número de contatos na campanha atual. **Compatível, com ressalvas:** de 14,6% com 1 contato para 3,9% com 11 ou mais. O mês do contato e a forma de registro dos contatos pesam na leitura.
- **Pré-processamento:** divisão treino/teste 80/20 estratificada antes de qualquer parâmetro, `duration` excluída por vazamento e três decisões documentadas: D1 (`"unknown"` como categoria), D2 (código `pdays = -1`) e D3 (extremos limitados aos percentis 1 e 99 do treino).
- **Limitação principal:** a taxa de assinatura sobe de 3,4% no início do arquivo para 31,6% no fim, e a base não tem ano nem identificador de cliente. As associações são descritivas, sem teste estatístico e sem conclusão causal.

## Autor

Gabriel Cordeiro
