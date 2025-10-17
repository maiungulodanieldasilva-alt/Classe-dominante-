import random
import time

# =========================================
# ROBÔ - ESTRATÉGIA CLASSE DOMINANTE (Last Digit)
# =========================================

# CONFIGURAÇÕES DO USUÁRIO
min_chance = 60        # Percentual mínimo para a classe dominante começar a operar
analisados = 100       # Quantos últimos dígitos analisar
valor_base = 0.35      # Valor base da operação
modo_operacao = "seguro"  # Pode ser "seguro" ou "agressivo"

# SIMULAÇÃO DE ÚLTIMOS DÍGITOS (em uso real viria da API)
def gerar_digitos():
    return [random.randint(0, 9) for _ in range(analisados)]

# CLASSIFICAÇÃO DAS CLASSES
classe_A = [3, 4, 5, 6, 7, 8]  # Classe dominante 1
classe_B = [0, 1, 2, 9]        # Classe dominante 2

# FUNÇÃO PRINCIPAL DE ANÁLISE
def analisar_classe():
    digitos = gerar_digitos()
    total_A = sum(1 for d in digitos if d in classe_A)
    total_B = sum(1 for d in digitos if d in classe_B)

    perc_A = (total_A / analisados) * 100
    perc_B = (total_B / analisados) * 100

    print(f"\n📊 Análise de {analisados} últimos dígitos:")
    print(f"Classe A (3-8): {perc_A:.2f}%")
    print(f"Classe B (0,1,2,9): {perc_B:.2f}%")

    if perc_A >= min_chance:
        return "Classe A"
    elif perc_B >= min_chance:
        return "Classe B"
    else:
        return None

# EXECUÇÃO DAS OPERAÇÕES
def executar_operacao():
    classe = analisar_classe()
    if classe:
        print(f"✅ Classe dominante detectada: {classe}")
        valor = valor_base * (1.5 if modo_operacao == "agressivo" else 1)
        print(f"💰 Operando com {valor:.2f} USD na {classe}")
        # Aqui é onde entraria a API da Deriv futuramente
        print("⏳ Operação simulada... aguardando resultado.")
        time.sleep(2)
        resultado = random.choice(["WIN", "LOSS"])
        print(f"🎯 Resultado: {resultado}\n")
    else:
        print("⚠️ Nenhuma classe dominante encontrada. Aguardando nova análise...\n")

# LOOP PRINCIPAL
def iniciar_robo():
    print("🤖 Robô de Classe Dominante iniciado!")
    print("Analisando mercado...\n")
    while True:
        executar_operacao()
        time.sleep(5)  # espera 5 segundos entre análises

# INÍCIO
if __name__ == "__main__":
    iniciar_robo()
