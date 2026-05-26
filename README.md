# Quest-o-2-26-05-26
Questão 2 26/05/26

1. O que é uma fila em programação?
Pensa na fila do banco ou do caixa do supermercado. Quem chega primeiro, entra na frente da fila e é atendido primeiro. Quem chega depois, vai para o final da fila e precisa esperar todo mundo que já estava lá ser atendido. Em programação, uma fila é exatamente essa estrutura de dados: você insere elementos sempre no final e remove sempre do início.

2. A principal regra e o conceito de FIFO
A regra de ouro aqui é: o primeiro que entra é o primeiro que sai.
Daí vem a sigla FIFO (First In, First Out). É o oposto da pilha. Se os números 10, 20 e 30 entrarem nessa ordem, o 10 está na frente. Portanto, ele será o primeiro a ser removido.

Mão na Massa com Python (Exercícios 3 ao 11)
Em Python, podemos simular uma fila usando uma lista comum. O método .append() insere no final da fila (topo da lista) e o método .pop(0) remove explicitamente o elemento do índice 0 (o início da fila).

3. Criar uma fila vazia
Python
fila = []
4. Adicionar 5 elementos usando append()
Python
fila.append("Cliente A")
fila.append("Cliente B")
fila.append("Cliente C")
fila.append("Cliente D")
fila.append("Cliente E")
5. Remover o primeiro elemento usando pop(0) e exibir
Python
removido = fila.pop(0)
print("Elemento removido da frente da fila:", removido)
6. Adicionar 10, 20, 30, 40 e exibir a fila completa
Python
numeros = []
numeros.append(10)
numeros.append(20)
numeros.append(30)
numeros.append(40)

print("Fila completa:", numeros)
7. Remover todos os elementos, um por um, exibindo cada um
Python
minha_fila =

while len(minha_fila) > 0:
    removido = minha_fila.pop(0)
    print(f"Atendido/Removido: {removido}")
8. Verificar se a fila está vazia antes de remover
Python
teste_fila = []

if not teste_fila:
    print("A fila está vazia! Ninguém para atender.")
else:
    teste_fila.pop(0)
9. Fila de pessoas e mostrar quem é o primeiro
Python
pessoas = ["Ana", "Bruno", "Carlos", "Diana"]

if pessoas:
    print("O primeiro da fila é:", pessoas)
10 e 11. Ler 5 nomes, armazenar e exibir na mesma ordem
Python
nomes = []

# Lendo os 5 nomes
for i in range(5):
    nome = input(f"Digite o {i+1}º nome para a fila: ")
    nomes.append(nome)

print("\nChamando as pessoas (mesma ordem em que chegaram):")
# Removendo do início (o comportamento natural da fila mantém a ordem de chegada)
while nomes:
    print(nomes.pop(0))
Criando Funções Próprias (Exercícios 12 ao 15)
Encapsular a lógica em funções deixa o código profissional e fácil de ler.

Python
# 12. Função para enfileirar
def enfileirar(fila, valor):
    fila.append(valor)

# 13. Função para desenfileirar
def desenfileirar(fila):
    if not esta_vazia(fila):
        return fila.pop(0)
    return "A fila já está vazia!"

# 14. Função para olhar o primeiro sem remover
def primeiro(fila):
    if not esta_vazia(fila):
        return fila
    return "Fila vazia"

# 15. Função para verificar se está vazia
def esta_vazia(fila):
    return len(fila) == 0
Aplicações Práticas e Menus (Exercícios 16 ao 20)
16 e 17. Simulação de Fila de Atendimento com Menu Interativo
Python
fila_atendimento = []

while True:
    print("\n--- SISTEMA DE FILA ---")
    print("1. Enfileirar (Chegou cliente)")
    print("2. Desenfileirar (Atender próximo)")
    print("3. Mostrar primeiro da fila")
    print("4. Mostrar fila completa")
    print("5. Sair")
    
    opcao = input("Escolha uma opção: ")
    
    if opcao == "1":
        nome_cliente = input("Digite o nome do cliente: ")
        fila_atendimento.append(nome_cliente)
        print(f"'{nome_cliente}' entrou no final da fila.")
        
    elif opcao == "2":
        if fila_atendimento:
            atendido = fila_atendimento.pop(0)
            print(f"Cliente '{atendido}' foi atendido e saiu da fila.")
        else:
            print("Não há ninguém na fila!")
            
    elif opcao == "3":
        if fila_atendimento:
            print(f"Próximo a ser atendido: {fila_atendimento}")
        else:
            print("A fila está vazia.")
            
    elif opcao == "4":
        print("Fila atual:", fila_atendimento)
        
    elif opcao == "5":
        print("Encerrando o sistema...")
        break
    else:
        print("Opção inválida!")
18. Organizar ordem de impressão de documentos
Python
fila_impressao = []

print("=== Gerenciador de Impressão ===")
for i in range(3):
    doc = input(f"Digite o nome do {i+1}º documento para enviar à impressora: ")
    fila_impressao.append(doc)

print("\nIniciando a impressão dos arquivos...")
while fila_impressao:
    documento_atual = fila_impressao.pop(0)
    print(f"Imprimindo: [ {documento_atual} ] ... Concluído!")
19. Simular fila de senhas de atendimento
Python
fila_senhas = ["Senha 001", "Senha 002", "Senha 003", "Senha 004"]

print("=== Painel Eletrônico ===")
while fila_senhas:
    input("Pressione Enter para chamar a próxima senha...")
    senha_atual = fila_senhas.pop(0)
    print(f"🔔 DIN-DON! {senha_atual}, favor dirigir-se ao guichê.")
    
print("\nTodas as senhas do dia foram atendidas.")
20. Caso do Mundo Real: Fila de Streaming / Buffer de Vídeo
No mundo real, filas são usadas intensamente em redes e streams de vídeo (como YouTube e Netflix). Quando você assiste a um vídeo, os pedaços (chunks) do arquivo que vêm pela internet chegam em uma velocidade variável. Eles entram em uma fila na memória (o famoso buffer). O player de vídeo remove esses pedaços do início da fila para reproduzir na tela na ordem exata em que eles foram transmitidos.

Exemplo simples simulando o processamento de pacotes de dados de um vídeo:

Python
import time

# O buffer recebe os pacotes de vídeo que chegam da internet
buffer_video = []

print("🎬 Baixando partes do vídeo para o buffer...")
buffer_video.append("Pacote_Segundos_0_a_5")
buffer_video.append("Pacote_Segundos_5_a_10")
buffer_video.append("Pacote_Segundos_10_a_15")

print("Estado do Buffer:", buffer_video)

print("\n▶️ Iniciando reprodução do vídeo...")
while buffer_video:
    # O player consome sempre o primeiro pacote que chegou
    pacote_reproduzido = buffer_video.pop(0)
    print(f"Reproduzindo na tela: {pacote_reproduzido}")
    time.sleep(1) # Simula o tempo passando

print("\nVídeo finalizado ou aguardando mais internet!")
