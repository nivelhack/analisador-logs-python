
# Analisador Simples de Logs em Python

Script em Python desenvolvido para ler arquivos de log em texto e contabilizar ocorrências de eventos e tentativas de falha de login por IP em arquivos de teste locais.

## 📌 Objetivo
Demonstrar automação básica de leitura e sumarização de logs, habilidade essencial em rotinas de monitoramento e análise de segurança (Blue Team / SOC).

## ▶️ Como executar
1. Certifique-se de ter o Python 3 instalado.
2. Mantenha o arquivo `sample_auth.log` na mesma pasta que o script `analisador_logs.py`.
3. No terminal, execute o comando abaixo:

python analisador_logs.py

## 📂 Arquivos do projeto
- `analisador_logs.py`: script principal que realiza a leitura do arquivo e exibe o resumo.
- `sample_auth.log`: arquivo de exemplo contendo registros simulados de autenticação para testes.

## 🛠️ Conceitos praticados
- Leitura segura de arquivos com `pathlib.Path` e `open()`
- Contagem estruturada de eventos com `collections.Counter`
- Extração simples de campos em linhas de log (evento e endereço IP)


# LOGS:
[ **2026-12-23 10:01:12 FAILED_LOGIN ip=192.168.1.10 user=admin**

**2026-12-23 10:01:20 FAILED_LOGIN ip=192.168.1.10 user=admin**

**2026-12-23 10:02:05 SUCCESS_LOGIN ip=192.168.1.25 user=ana**

**2026-12-23 10:03:11 FAILED_LOGIN ip=10.0.0.8 user=root** ]

# Analisador de logs com python:

from collections import Counter
from pathlib import Path


def analisar_log(caminho_arquivo: str) -> dict:
    caminho = Path(caminho_arquivo)
    if not caminho.exists():
        raise FileNotFoundError(f"Arquivo não encontrado: {caminho_arquivo}")

    contagem_eventos = Counter()
    contagem_ips_falha = Counter()

    with caminho.open("r", encoding="utf-8") as arquivo:
        for linha in arquivo:
            linha = linha.strip()
            if not linha:
                continue

            partes = linha.split()
            evento = next((p for p in partes if p in {"FAILED_LOGIN", "SUCCESS_LOGIN"}), "OUTRO")
            contagem_eventos[evento] += 1

            if evento == "FAILED_LOGIN":
                ip_parte = next((p for p in partes if p.startswith("ip=")), None)
                if ip_parte:
                    ip = ip_parte.split("=", 1)[1]
                    contagem_ips_falha[ip] += 1

    return {
        "eventos": dict(contagem_eventos),
        "ips_falha": dict(contagem_ips_falha),
    }

# if __name__ == "__main__":
    resumo = analisar_log("sample_auth.log")
    print("Resumo de eventos:", resumo["eventos"])
    print("Tentativas falhas por IP:", resumo["ips_falha"])

# Analisador de Logs em Python (com exportação CSV)

Script em Python desenvolvido para ler arquivos de log em texto, contabilizar eventos de autenticação e exportar as tentativas de login falhas por endereço IP para um relatório em formato CSV.

## 📌 Objetivo
Demonstrar automação prática de leitura, sumarização e geração de relatórios a partir de logs, habilidade comum em rotinas de monitoramento e análise de segurança (Blue Team / SOC).

## ▶️ Como executar
1. Certifique-se de ter o Python 3 instalado.
2. Mantenha o arquivo de log (ex.: `sample_auth.log`) na mesma pasta que o script `analisador_logs.py`.
3. No terminal, execute passando o nome do arquivo como argumento:

python analisador_logs.py sample_auth.log

*(Caso prefira rodar apenas `python analisador_logs.py`, o programa pedirá que você digite o caminho do arquivo no terminal.)*

## 📂 Arquivos do projeto
- `analisador_logs.py`: script principal que lê o log, exibe o resumo no terminal e gera o relatório CSV.
- `sample_auth.log`: arquivo de exemplo contendo registros simulados de autenticação para testes.
- `relatorio_falhas.csv`: arquivo gerado automaticamente após a execução, listando os IPs e a quantidade de tentativas falhas em ordem decrescente.

## 🛠️ Conceitos praticados
- Leitura segura de arquivos com `pathlib.Path` e `open()`
- Contagem estruturada de eventos com `collections.Counter`
- Uso de argumentos de linha de comando com `sys.argv`
- Exportação de dados estruturados para CSV com o módulo `csv`
- Tratamento de exceções (`FileNotFoundError`)
