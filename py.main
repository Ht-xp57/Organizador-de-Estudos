# Organizador de Estudos
# Projeto em Python para cadastrar tarefas de estudo pelo terminal.
# As tarefas ficam salvas no arquivo tarefas.json, então não se perdem
# quando o programa é fechado.

import csv
import json
import os

# Nome do arquivo onde as tarefas serão salvas
ARQUIVO_TAREFAS = "tarefas.json"
ARQUIVO_CSV = "tarefas.csv"


def carregar_tarefas():
    """Lê as tarefas do arquivo JSON. Se o arquivo não existir, retorna lista vazia."""
    if not os.path.exists(ARQUIVO_TAREFAS):
        return []

    with open(ARQUIVO_TAREFAS, "r", encoding="utf-8") as arquivo:
        return json.load(arquivo)


def salvar_tarefas(tarefas):
    """Salva a lista de tarefas no arquivo JSON."""
    with open(ARQUIVO_TAREFAS, "w", encoding="utf-8") as arquivo:
        json.dump(tarefas, arquivo, ensure_ascii=False, indent=2)


def adicionar_tarefa(tarefas):
    """Pede os dados ao usuário e adiciona uma nova tarefa na lista."""
    materia = input("Matéria: ").strip()
    descricao = input("Descrição da tarefa: ").strip()
    prazo = input("Prazo (ex.: 20/12/2026): ").strip()

    # Não deixa cadastrar tarefa sem matéria ou sem descrição
    if not materia or not descricao:
        print("Matéria e descrição são obrigatórias.")
        return

    tarefa = {
        "materia": materia,
        "descricao": descricao,
        "prazo": prazo,
        "concluida": False,
    }
    tarefas.append(tarefa)
    salvar_tarefas(tarefas)
    print("Tarefa adicionada com sucesso!")


def listar_tarefas(tarefas):
    """Mostra todas as tarefas numeradas, com status de concluída ou pendente."""
    if not tarefas:
        print("Nenhuma tarefa cadastrada ainda.")
        return

    print("\n--- Minhas tarefas ---")
    for numero, tarefa in enumerate(tarefas, start=1):
        status = "✔ concluída" if tarefa["concluida"] else "○ pendente"
        print(
            f"{numero}. [{status}] {tarefa['materia']} - "
            f"{tarefa['descricao']} (prazo: {tarefa['prazo'] or 'sem prazo'})"
        )


def concluir_tarefa(tarefas):
    """Marca uma tarefa como concluída pelo número dela na lista."""
    listar_tarefas(tarefas)
    if not tarefas:
        return

    escolha = input("Número da tarefa concluída: ").strip()

    # Confere se a pessoa digitou um número válido
    if not escolha.isdigit():
        print("Digite apenas o número da tarefa.")
        return

    numero = int(escolha)
    if numero < 1 or numero > len(tarefas):
        print("Esse número não existe na lista.")
        return

    # A lista começa na posição 0, por isso subtraímos 1
    tarefas[numero - 1]["concluida"] = True
    salvar_tarefas(tarefas)
    print("Tarefa marcada como concluída. Bom trabalho!")


def exportar_csv(tarefas):
    """Exporta as tarefas para um arquivo CSV, que abre no Excel/Google Planilhas."""
    if not tarefas:
        print("Nenhuma tarefa para exportar.")
        return

    with open(ARQUIVO_CSV, "w", newline="", encoding="utf-8") as arquivo:
        escritor = csv.writer(arquivo)
        escritor.writerow(["materia", "descricao", "prazo", "concluida"])
        for tarefa in tarefas:
            escritor.writerow(
                [
                    tarefa["materia"],
                    tarefa["descricao"],
                    tarefa["prazo"],
                    "sim" if tarefa["concluida"] else "nao",
                ]
            )
    print(f"Tarefas exportadas para {ARQUIVO_CSV}.")


def mostrar_menu():
    print("\n=== Organizador de Estudos ===")
    print("1. Adicionar tarefa")
    print("2. Listar tarefas")
    print("3. Concluir tarefa")
    print("4. Exportar para CSV")
    print("0. Sair")


def main():
    tarefas = carregar_tarefas()

    while True:
        mostrar_menu()
        opcao = input("Escolha uma opção: ").strip()

        if opcao == "1":
            adicionar_tarefa(tarefas)
        elif opcao == "2":
            listar_tarefas(tarefas)
        elif opcao == "3":
            concluir_tarefa(tarefas)
        elif opcao == "4":
            exportar_csv(tarefas)
        elif opcao == "0":
            print("Até logo! Bons estudos.")
            break
        else:
            print("Opção inválida, tente de novo.")


if __name__ == "__main__":
    main()
