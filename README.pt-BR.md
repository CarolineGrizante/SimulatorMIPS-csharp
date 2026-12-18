<h1 align="center"> Simulador MIPS em C# com WPF </h1>

<p align="center">
  Este é um simulador MIPS desenvolvido em <strong>C#</strong> com interface gráfica <strong>WPF</strong>, inspirado no simulador <strong>MARS (MIPS Assembler and Runtime Simulator)</strong>. Ele foi criado com o objetivo de facilitar o aprendizado e a visualização do funcionamento da arquitetura MIPS de forma prática e didática.
</p>

<p align="center">
  <a href="README.md">🇺🇸 Read in English</a>
</p>

---

## Funcionalidades

- Interface gráfica intuitiva e moderna usando WPF
- Montagem e simulação de instruções MIPS
- Suporte a um subconjunto de instruções MIPS (como `add`, `sub`, `lw`, `sw`, etc.)
- Visualização em tempo real dos registradores e da memória
- Execução passo a passo (`step`) ou contínua (`run`)
- Destaque de instrução atual em execução
- Logs de execução e mensagens de erro amigáveis

---

## Tecnologias Utilizadas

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

*Visualização dos Registradores*  
![Simulação](ImagesMIPS/MIPS-3.png)

---

### Animações (GIFs)

*Dados em texto carregados*  
![dados.txt](ImagesMIPS/MIPS-4.gif)

*Mudança do Clock*  
![Clock](ImagesMIPS/MIPS-5.gif)

*Visualização da Memória*  
![Simulação da Memória](ImagesMIPS/MIPS-6.gif)

---

## Estrutura do Projeto

O projeto é dividido em duas partes principais:
- **Interface gráfica (WPF):** Responsável por exibir a simulação de forma visual e interativa.
- **Lógica do simulador:** Contém toda a implementação do funcionamento interno da arquitetura MIPS (registradores, memória, instruções, etc.).

---

## Como executar

### Pré-requisitos
- [.NET SDK](https://dotnet.microsoft.com/download) instalado
- [Visual Studio](https://visualstudio.microsoft.com/) (recomendado para aplicações WPF no Windows)

### Passos
1. Clone esse repositório:
   ```bash
   git clone [https://github.com/CarolineGrizante/SimulatorMIPS-csharp.git](https://github.com/CarolineGrizante/SimulatorMIPS-csharp.git)
   ```
2. Entre na pasta do projeto:
   ```bash
   cd SimulatorMIPS-csharp
   ```
3. Abra o arquivo `.sln` no **Visual Studio** e pressione `F5` para compilar e executar o projeto.
   *(Ou execute `dotnet run` dentro da pasta específica do projeto, caso prefira usar o terminal.)*

---

## 📄 Licença

Este projeto é de código aberto e está disponível sob a [Licença MIT](LICENSE).
