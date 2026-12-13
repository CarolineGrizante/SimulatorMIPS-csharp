# Simulador MIPS em C# com WPF

Este é um simulador MIPS desenvolvido em C# com interface gráfica WPF, inspirado no simulador **MARS (MIPS Assembler and Runtime Simulator)**. Ele foi criado com o objetivo de facilitar o aprendizado e a visualização do funcionamento da arquitetura MIPS de forma prática e didática.

---

## Funcionalidades

- Interface gráfica intuitiva e moderna usando WPF.
- Montagem e simulação de instruções MIPS.
- Suporte a um subconjunto de instruções MIPS (como `add`, `sub`, `lw`, `sw`, etc).
- Visualização em tempo real dos registradores e da memória.
- Execução passo a passo (step) ou contínua (run).
- Destaque de instrução atual em execução.
- Logs de execução e mensagens de erro amigáveis.

---

## ⚙️ Tecnologias Utilizadas

- **Linguagem:** C#
- **Framework:** .NET (WPF)
- **IDE:** Visual Studio

---

## Capturas de Tela

### Simulação 

*Visualização da interface do Simulador*  
![Simulador Inicial](ImagesMIPS/MIPS-1.png)

*Dados em texto carregados*  
![dados.txt](ImagesMIPS/MIPS-2.png)

*Vizualização dos Registradores*  
![Simualação](ImagesMIPS/MIPS-3.png)

---

### Animações (GIFs)

*Dados em texto carregados*  
![dados.txt](ImagesMIPS/MIPS-4.gif)

*Mudança do Clock*  
![Clock](ImagesMIPS/MIPS-5.gif)

*Vizualização da Memória*  
![Simulação da Memória](ImagesMIPS/MIPS-6.gif)

---

## Estrutura do Projeto
O projeto é dividido em duas partes principais:
- Interface gráfica (WPF): Responsável por exibir a simulação de forma visual e interativa.
- Lógica do simulador: Contém toda a implementação do funcionamento interno da arquitetura MIPS (registradores, memória, instruções, etc.).

---
## Como executar

1. Clone esse repositório:

```bash
git clone https://github.com/CarolineGrizante/SimulatorMIPS-csharp.git


