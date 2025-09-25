print("Deus, tenha misericórdia de mim, Senhor")
def contadora_t(tupla):
    """Aqui eu crio uma função que conta quanto elementos há numa tupla. Usarei tartamento de erros e validações de entrada. param1: Receberá a lista cujo elemento será contado. return: Me retornará o elemento contado em quantidade. 1️⃣ Fogo 🔥 → \U0001F525  
    🔍Lupa: \U0001F50D
     2️⃣ Atenção ⚠️ → \U000026A0   
    ✅ Correto : \U00002705  
     3️⃣ Erro crítico ❌ → \U0000274C
    🧐examinando: \U0001F9D0 
    Mão Acenando 👋 → \U0001F44B
    🔚 Fim/Encerramento → \U0001F51A 
    ✍ Emoji de caneta: \U0000270D
    📋 Emoji de lista: \U0001F4CB"""
    while True:
        try:
            print(f"\n\U0001f525 Qual destes elementos você quer contar em sua tupla:\n{tupla}")
            
            entrada = input(f"\U0001f525 Qual elemento da tupla você quer contar? Coloque em numero ou 'sair' para encerrar.\n").strip()

            if entrada.lower() == 'sair':
                print(f"\n\U0001f44b você optou por encerrar a contagem de seus elementos.")
                break
            
            elif not entrada.replace(".", "").isdigit():
                raise ValueError(f"\n\U000026a0 Digite o elemento que vc quer contar em numero ou 'sair' para encerrar.")
            
            entrada = float(entrada)if "." in entrada else int(entrada)

            ocorrencias = tupla.count(entrada)
            
        except ValueError as e:
            print(f"\n\U000026a0 Possível causa do erro:{e}")
        except TypeError as t:
            print(f"\n\U000026a0 Possível causa do erro: {t}")
        
        else:
            print(f"\U0001f525 A contagem de quantidade de elementos está feita.\nO elemento '{entrada}' aparece {ocorrencias}x na tupla.")
            
        finally:
            print(f"\U0001f44b encerrando operação...")
    return
#contadora_t(tupla)


#print(tupla.index(4)) #→ Retorna o índice da primeira ocorrência do elemento

def indice_do_elemento(tupla):
    """vou criar uma função que retorna o indice do elemento passado como argumento.►param1: Recebe a tupla na qual será feita a verificação. ►While True: Gere um  loop até que a condição de break seja satisfeita.► Bloco Try; Trataremos dos possíveis erros.
      🔍Lupa: \U0001F50D
     2️⃣ Atenção ⚠️ → \U000026A0   
    ✅ Correto : \U00002705  
     3️⃣ Erro crítico ❌ → \U0000274C
    🧐examinando: \U0001F9D0 
    Mão Acenando 👋 → \U0001F44B
    🔚 Fim/Encerramento → \U0001F51A 
    ✍ Emoji de caneta: \U0000270D
    📋 Emoji de lista: \U0001F4CB
    """
    while True:
        try:
            print(f"\U0001f525 Eis a tupla para que vc possa se orientar\n{tupla}.")#► aqui eu printo a tupla para servir de orientação ao usuario.

            entrada = input(f"\U0001f525 Qual o elemento que vc quer saber o índice?\nDigite um número ou 'sair' para encerrar\n").strip()
            # ► aqui eu atribuo a entrada o input que o usuario vai digitar e através do metodo .strip() eu remoo espaços antes e depois da string para não haver erros, pois espaços em brancos são considerados caracteres.

            if entrada.lower() == 'sair':
                print(f"\U0001f44b Você optou por encerrar a operação de verificação via indice. Até mais.")
                break
            # ► Aqui eu valido se entrada, em minuscula, é igual a 'sair' que se for, encerrá o loop com o break e emite um print de encerrar operação.
            
            elif not entrada.replace(".", "").isdigit():
                raise ValueError(f"Digite um número válido para buscar o índice!")
            # ► Aqui é minha 1º validação onde verifico se há em entradas dados que contem ponto(".") quero saber mais sobre isto, pois não ssei o que o .replace() faz e depois eu verifico se todos os caracteres 'não são digitos, e se ão, lanço um raise especifico.
            
            entrada = float(entrada) if "." in entrada else int(entrada)
            # ► Aqui eu reatribua a entrada entrada em tipo float se houver um ponto nos dados de entrada, senão, ou seja senão há ponto que indicie um float, o meu else transformará tudo em dados do tipo inteiro.

            if entrada not in tupla:
                raise IndexError(f"\U000026a0 O elemento não existe na tupla!")
            # ► Aqui eu confirmo se o dado que o usuario quer saber o indice esta na tupla, se não estiver lanço um raise captando este impasse.    
     
            print(f"\U0001f525 O elemento '{entrada}' está no índice {tupla.index(entrada)} da tupla.")
            # ► aqui eu printo o elemento numa opração conjunta com o print se o dado passado se está na tupla, se não, os raise acima captam o erro.

            # ↕ Aqui eu trato os erros que meus raise alertaram.
        except ValueError as v:
            print(f"\n\U0000274c Possível causa do erro: {v}")
        except IndexError as ind:
            print(f"\n\U0000274c Possível causa de erro: {ind}")
        else:
            print(f"\n\U0001f525 Verificação de indice de elemento feita com sucesso.")
        # ► aqui este else, no try, funciona diferente do else do if, onde se não satisfaz o if, o else entra em ação, mas aquiu no bloco try o else somente será executado se o try ocorrer com sucesso.
        finally:
            print(f"\n\U0001f44b Encerrando operação...")
        # ► aqui eu encerro toda a operação do try de forma adequada e recomendada.

#indice_do_elemento(tupla)

# 📌 Funções úteis para trabalhar com tuplas
# Mesmo sendo imutáveis, você pode usar algumas funções embutidas do Python para manipulá-las: ✔ len(tupla) → Retorna o número de elementos.
# ✔ max(tupla) → Retorna o maior valor.
# ✔ min(tupla) → Retorna o menor valor.
# ✔ sum(tupla) → Retorna a soma dos elementos (se forem números).
# ✔ sorted(tupla) → Retorna uma nova lista ordenada a partir da tupla.
# ✔ tuple(iterável) → Converte um iterável (como listas ou strings) em uma tupla.

def tam_t(tupla):
    """Aqui eu crio uma função que me retornará o tamanho da tupla
    param1: Recebe a tupla que terá seu tamanha medido."""
    return len(tupla)
def maximo_t(tupla):
    """aqui eu crio uma função que me retornará o maior num. da tupla.
    Param1: recebe a tupla que será analisada qual elemento é o maior"""
    return max(tupla)
def minimo_t(tupla):
    """Aqui eu crio uma função que me retornará o menor elemento da tupla
    Param1; ecebe a tupla que será analisada qual elemento é o menor"""             
    return min(tupla)
def soma_t(tupla):
    """Aqui eu crio uma função que me retornará a soma dos elementos da tupla.
    Param1: Recebe a tupla que será somada em seus elementos"""
    return sum(tupla)
def ordem_t(tupla):
    """Aqui eu crio uma função que organizará a tupla em ordem crescente
    Param1: Recebe a tupla que será ordenada."""
    return sorted(tupla)

def opcao_tupla(tupla):
    """Aqui eu crio uma função que terá um mennu interativo com while true.
    Param1: receberá a tupla cujas opções seão aplicadas a ela.
    Bloco try: Trataremos possíveis erros que venham surgir derivados do que o usuario digitar.
       🔍Lupa: \U0001F50D
     2️⃣ Atenção ⚠️ → \U000026A0   
    ✅ Correto : \U00002705  
     3️⃣ Erro crítico ❌ → \U0000274C
    🧐examinando: \U0001F9D0 
    Mão Acenando 👋 → \U0001F44B
    🔚 Fim/Encerramento → \U0001F51A 
    ✍ Emoji de caneta: \U0000270D
    📋 Emoji de lista: \U0001F4CB
    """
    opcoes_validas = ["max", "min", "som", "tam", "ordem", "sair"]
    # ► aqui eu posso criar uma variael do tipo list que irá conter as opções?

    while True:
        try:
            print(f"\U0001f525 Seja bem vindo ao menu interativo de manipulação da tupla.\nDigite 'max' se quer saber o elemento maximo da tupla.\nDigite 'min' se quer saber o elemento minimo da tupla.\nDigite 'som' vc deseja somar os elementos da tupla.\nDigite 'tam' se quer saber o tamanho máximo da tupla.\nDigite 'ordem' se quer ordenar sua tupla em ordem crescente.\nDigite 'sair' se já encerrou sua operação de manipulação de tupla.")

            opcao = input(f"\n\U0001f525 Qual opção de manipulação da sua tupla vc vai querer?\U0001f525\n").strip().lower()
            # ► aqui se eu colocar este lower() eu vou transformar todo este input em minuscula?
            
            if opcao == 'sair':
                print(f"\U0001f44b Quando quiser manusear a sua tupla, volte. Até mais.\U0001f44b ")
                break
            # ► Aqui, se opcao for igual sair, o loop interativo encerrar-se-á.

                        
            if not isinstance(opcao, str) and not opcao:
                raise TypeError(f"\U0000274c Por favor, digite a opção de forma correta.\n(A forma correta está no munu principal. Escreva as opções somente com letras e vogais sem números e/ou símbolos.)")

            if opcao not in opcoes_validas:
                raise Exception(f"\U0000274c Esta opção não é válida. Confira o menu.")

            # if not opcao.isalpha():
            #     raise ValueError(f"\U0000274c Por favor digite conforme esta escrito na descrição principal.")
            # ► Aqui eu verifico se há dados em opcao e se há há, se são do tipo alfabeticos.
                     
            if  opcao.lower() == 'max':
                print(f"\U0001f525 você optou pos querer saber o elemento maximo da tupla.")
                print(f"\n\U0001f525 O elemento maximo da tupla é: {maximo_t(tupla)}")

            elif  opcao.lower() == 'min':
                print(f"\U0001f525 você optou pos querer saber o elemento mínimo da tupla.")
                print(f"\n\U0001f525 O elemento mínimo da tupla é: {minimo_t(tupla)}")

            elif  opcao.lower() == 'tam':
                print(f"\U0001f525 você optou pos querer saber o tamanho maximo da tupla.")
                print(f"\n\U0001f525 Esta tupla contém: {tam_t(tupla)} elementos em seu interior.")

            elif  opcao.lower() == 'ordem':
                print(f"\U0001f525 você optou pos querer ordenar a tupla.")
                print(f"\n\U0001f525 A organização da tupla em ordem crescente é: {ordem_t(tupla)}")

            elif  opcao.lower() == 'som':
                print(f"\U0001f525 você optou pos querer somaros elementos da tupla.")
                print(f"\n\U0001f525 A soma dos elementos da tupla é: {soma_t(tupla)}")

            else:
                print(f"\U0000274c Escolha somente as opções válidas e que estão descritas no menu interativo.")

        except TypeError as t:
            print(f"\U000026a0 Possivelmente causa do erro: {t}")
        except Exception as e:
            print(f"\U000026a0 Possível causa do erro: {e}")
        else:
            print(f"\U0001f525 Tudo correu como esperado.")
        finally:
            print(f"\U0001f44b Encerrando operação...")
    return 

print(f"\U0001f525 Meu Deus, Tu és Meu TUDO.\nAjuda-me em meus estudos de Python, Senhor, por favor, Meu PAI! \U0001f525\n")

tupla = (1, 2, 3, 4, 5, 7, 1.0, 5.2, 3.5, 1, 1, 1, 1)

opcao_tupla(tupla)