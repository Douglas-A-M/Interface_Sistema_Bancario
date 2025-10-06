# Interface_Sistema_Bancario

def menu():
    menu = """ ===== Bem-Vindo ao Banco Pycharm =====

    Pressione
    [1]\tSacar
    [2]\tDepósito
    [3]\tExtrato
    [4]\tCriar Usuário
    [5]\tCriar Conta-Corrente
    [6]\tDados Conta
    [0]\tSair
    =>"""
    return input(menu)

def depositar(saldo, valor, extrato, /):
    if valor > 0:
        saldo += valor
        extrato += f"Depósito:\tR$ {valor:.2f}\n"
        print("\n=== Depósito realizado com sucesso! ===")
    else:
        print("\nOperação negada, valor informado não é válido!")

    return saldo, extrato


def sacar(*, saldo, valor, extrato, limite, numero_saques, limite_saques):
    excedeu_saldo = valor > saldo
    excedeu_limite = valor > limite
    excedeu_saques = numero_saques >= limite_saques
    if excedeu_saldo:
        print("Você não possui esse valor, tente novamente!")
    elif excedeu_limite:
        print("O valor está acima do seu limite, tente novamente com outro valor!")
    elif excedeu_saques:
        print("Operação falhou, numero de saques atingiu limite!")
    elif valor > 0:
        saldo -= valor
        extrato += f"Saque de R${valor: .2f}"
        numero_saques += 1
    else:
        print("\nO valor informado é inválido, tente novamente")
    return saldo, extrato


def exibir_extrato(saldo, /, *, extrato):
    print(""" ======EXTRATO====== """)
    print("Não foram realizadas movimentações." if not extrato else extrato)
    print(f"Seu saldo é: R$ {saldo: .2f}")
    print(""" =================== """)


def criar_usuario(usuarios):
    cpf = input("Informe seu CPF(somente números):")
    usuario = log_usuario(cpf, usuarios)
    if usuario:
        print("\nJá existe usuário com esse CPF!")
        return
    nome = input("Informe o seu nome completo: ")
    data_nascimento = input("Informe sua data de nascimento(dd-mm-aaaa): ")
    endereço = input("Informe seu endereço(logradouro, nro - bairro - cidade/sigla estado): ")
    usuarios.append({"nome": nome, "data_nascimento": data_nascimento, "cpf": cpf, "endereço": endereço})
    print("Usuário criado com sucesso!")


def log_usuario(cpf, usuarios):
    usuarios_filtrados = [usuario for usuario in usuarios if usuario["cpf"] == cpf]
    return usuarios_filtrados[0] if usuarios_filtrados else None


def criar_conta(agencia, numero_conta, usuarios):
    cpf = input("Informe o CPF do usuário: ")

    if usuarios:
        print("Conta criada com sucesso!")
        return {"agencia": agencia, "numero_conta": numero_conta, "usuario": usuarios}
    print("\n Usuário não encontrado, criação de conta cancelada, voltando ao MENU!")


def contas_cadastradas(contas):
    for conta in contas:
        linha = f"""
        Agência:{conta["agencia"]}\n
        Conta: {conta["numero da conta"]}\n
        Titular da Conta: {conta["usuario"]["nome"]}\n
"""
        print("=" * 100)
        print(linha)


def main():
    saldo = 0
    limite = 500
    extrato = ""
    numero_saques = 0
    LIMITE_SAQUES = 3
    AGENCIA = "0001"
    usuarios = []
    contas = []

    while True:
        opcao = menu()

        if opcao == "1":
            valor = float(input("Informe o valor do saque: "))

            saldo, extrato = sacar(
                saldo=saldo,
                valor=valor,
                extrato=extrato,
                limite=limite,
                numero_saques=numero_saques,
                limite_saques=LIMITE_SAQUES,
            )
        elif opcao == "2":
            valor = float(input("Qual a quantia que deseja depositar: R$"))
            saldo, extrato = depositar(saldo, valor, extrato)

        elif opcao == "3":
            exibir_extrato(saldo, extrato=extrato)

        elif opcao == "4":
            criar_usuario(usuarios)

        elif opcao == "5":
            numero_conta = len(contas) + 1
            conta = criar_conta(AGENCIA, numero_conta, usuarios)
            if conta:
                contas.append(conta)

        elif opcao == "6":
            print(contas)

        elif opcao == "0":
            break
        else:
            print("Opção inválida! Tente novamente com uma opção válida!")


main()
