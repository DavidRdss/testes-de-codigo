# testes-de-codigo

testes em python

contador = 0

while contador <= 3:
    contador += 1
    print(contador)

while True:
    if 3 > 2:
        print('okarum')
        break
    else:
        print('kaka')
        break

        lista = ['naruto', 're: zero', 'Dragon ball', 'os setes pecados capitais']
def adicionar_anime(lista):
    anime = input('Deseja adicionar qual Anime a sua lista? ')
    lista.append(anime)
    print(f'vc adicionou: {lista} a sua lista')

    while True:

        escolha = input('Deseja adicionar outro Anime? (Digite S pra (sim) e N para (sair)) ')
        escolha.casefold()

        if escolha == 's':
            novo_anime = input('adicione o novo anime')
            lista.append(novo_anime)
        elif escolha == 'n':
            print('fim do pragrama')    
            break

        else:
            print('opção invalida digite (S) ou (N)')

    return f'Sua lista final de animes: {lista}'

#chamada da função
adicionar_anime(lista)
#print(f'Sua lista final de animes: {lista}')

lista_de_compras = int(input('Olá usuario, quantos itens vc deseja adicionar a sua lista de compras?'))

lista_vazia = []

for quantidade in range(lista_de_compras):
    nome_do_item = input(f'Qual o nome dos itens que vc deseja adicionar a lista? {quantidade + 1}:')
    lista_vazia.append(nome_do_item)

while True:
    escolha = input('Deseja adicionar outro item à sua lista de compras? (S/N) ')
    escolha.casefold()

    if escolha == 's':
        novo_item = input('Adicione o nome do novo item à lista de compras: ')
        lista_vazia.append(novo_item)
    elif escolha == 'n':
        print('Você selecionou (N), então acabou. Fim do programa.')
        break  
    else:
        print('Opção inválida! Digite (S) ou (N).')

print('Aqui está a sua lista de compras usuário:')
print(lista_vazia)

item_remover = input("olá usuario pfv digite o nome do item que deseja remover: ")

if item_remover in lista_vazia:
    lista_vazia.remove(item_remover)
    print(f"O item: '{item_remover}' foi removido da sua lista com sucesso!")
else:
   print(f"O item: '{item_remover}' não foi encontrado na lista, pfv escreva o nome do item que vc deseja remnover.")

print("Lista final de compras:")
print(lista_vazia)

