# Organizador de Estudos em Python

Programa de terminal para organizar tarefas de estudo: cadastrar, listar, concluir e exportar, com os dados salvos em arquivo JSON.

## O que o projeto faz

- Adiciona tarefas com matéria, descrição e prazo
- Lista tarefas pendentes e concluídas
- Marca tarefas como concluídas
- Salva tudo em `tarefas.json` (não perde ao fechar o programa)
- Exporta a lista para `tarefas.csv`, que abre no Excel ou Google Planilhas

## Tecnologias

- Python 3
- Bibliotecas padrão: `json`, `csv` e `os`

## Como rodar

1. Tenha o Python 3 instalado
2. Baixe ou clone este repositório
3. No terminal, dentro da pasta do projeto, rode:

```bash
python main.py
```

4. Use o menu digitando o número da opção desejada

## O que aprendi

- Organizar o código em funções, cada uma com uma responsabilidade
- Usar listas e dicionários para guardar dados
- Ler e escrever arquivos JSON e CSV
- Validar o que o usuário digita antes de usar

## Como usei IA

Desenvolvi este projeto com ajuda de IA generativa: pedi a estrutura inicial do programa, explicações sobre JSON e CSV e revisão do código. Testei cada funcionalidade no meu computador, ajustei mensagens e validei o comportamento antes de publicar.

## Próximos passos

- Ordenar tarefas por prazo
- Filtrar por matéria
- Criar uma interface gráfica simples
