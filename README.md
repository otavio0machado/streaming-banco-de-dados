# Streaming de Música

Projeto final da disciplina de Banco de Dados I — PUCRS, Equipe E.

## Entrega

[Baixar o ZIP com todos os arquivos da entrega](Streaming_Equipe_E.zip?raw=true).

Os arquivos também estão disponíveis na pasta [Entrega](Entrega):

- [Relatório do projeto](Entrega/Relatorio_Streaming.pdf)
- [Modelo conceitual](Entrega/Modelo_Conceitual.pdf)
- [Modelo lógico e físico](Entrega/Modelo_Logico_Fisico.pdf)
- [Script SQL completo](Entrega/Streaming_Oracle.sql)
- [Links do BRModelo](Entrega/Links_BRModelo.txt)

## Modelos no BRModelo

- [Modelo conceitual](https://app.brmodeloweb.com/publicview/6b0eb629b4a2722830bd7373)
- [Modelo lógico e físico](https://app.brmodeloweb.com/publicview/6b0eb614b4a2722830bd736b)

Os dois links são públicos e podem ser abertos sem login.

## Arquivos editáveis

- [Relatório em Word](Relatorio_Streaming_editavel.docx?raw=true)
- [Modelos e editor local do BRModelo](BRModelo_Editavel.zip?raw=true)

O pacote do BRModelo inclui um arquivo `LEIA-ME.md` com as instruções de uso e as licenças do software.

## Execução do SQL

O script foi validado no Oracle Database 23ai com SQL*Plus. Ele contém a criação das tabelas, a carga dos dados e as sete consultas, nessa ordem.

Execute em um esquema vazio. No SQL*Plus, estando conectado e com a pasta do projeto como diretório atual:

```sql
@Entrega/Streaming_Oracle.sql
```

## Integrantes

- Otávio da Silva Machado — 26108750
- Lucca Martins Fortes Luz — 25102027
- Flavio Alan Fonseca da Silva — 23112183
- Bruno Lontra Gomes — 251004727
- André Matheus da Silva Mariante — 231122409
- Leonardo Zarpellon — 26180577
