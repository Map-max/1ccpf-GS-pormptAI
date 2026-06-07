# 1ccpf-GS-pormptAI# 🚀 Mission Control AI — AURORA-7

**Integrantes:**
- Matehus Anciães Patelli — RM: 567261

---

## 📋 Descrição do Projeto

Sistema de monitoramento de missão espacial desenvolvido em Python.
Utiliza o modelo de linguagem Llama 3.2:1b via Ollama para analisar
dados simulados de temperatura, energia, comunicação e status do módulo,
gerando alertas automáticos e análises em linguagem natural quando a
missão entra em situação crítica.

---

## 🤖 Como a IA está envolvida

A IA recebe os dados operacionais de cada ciclo da missão e responde
como **ARIA** — o sistema de inteligência artificial da missão AURORA-7.
O modelo é o Llama 3.2:1b rodando localmente via Ollama no Google Colab,
sem necessidade de conta ou chave de API.

---

## 🖥️ Demonstração

![Dados da missão](<img width="1653" height="483" alt="image" src="https://github.com/user-attachments/assets/72638cc7-4e87-4250-ad4b-9d185503e12b" />)
![Alerta crítico](<img width="1513" height="310" alt="image" src="https://github.com/user-attachments/assets/52e9feb4-a10a-4064-9eb9-ff757057312e" />)

---

## ⚙️ Tecnologias Utilizadas

- Python 3
- [Ollama](https://ollama.com) — servidor local de modelos de linguagem
- Llama 3.2:1b — modelo de linguagem
- Google Colab — ambiente de execução
- Biblioteca `ollama` (Python)
- Bibliotecas `random` e `time` (Python built-in)

---

## ▶️ Como Executar

Abra o notebook no Google Colab:

[Acessar Notebook](https://colab.research.google.com/drive/1xdQcsWD4UOHiTd7I2UuCMysQ-_H1d9Yf?usp=sharing)

Execute as células **em ordem**. O modelo Llama será instalado automaticamente na Célula 1.

**Requisitos:**
- Conta Google (para usar o Colab)
- Conexão com internet (para baixar o Ollama e o modelo)

---

## 📊 Parâmetros Monitorados

| Parâmetro   | Faixa Normal | Atenção      | Crítico          |
|-------------|-------------|--------------|------------------|
| Temperatura | 20°C – 75°C | 75°C – 85°C  | acima de 85°C    |
| Energia     | 30% – 100%  | 20% – 30%    | abaixo de 20%    |
| Comunicação | estável     | intermitente | falha            |
| Módulo      | operacional | degradado    | falha crítica    |

---

## 🎥 Vídeo de Demonstração

[Assistir ao vídeo]([https://link-do-video.com](https://youtu.be/_fDWWq417z0))

---

## 📁 Estrutura do Repositório

```
1ccpf-GS-pormptAI/
│
├── mission_control.ipynb   ← notebook principal
├── README.md               ← documentação do projeto
└── assets/
    ├── dados_missao.png    ← print situação normal
    └── alerta_critico.png  ← print situação crítica
```

---

*Desenvolvido para o Global Solution 2026.1 — FIAP*  
*Disciplina: Prompt and Artificial Intelligence*  
*Prof. Hercules Ramos*
