<h1 align="center"> MIPS Simulator in C# with WPF </h1>

<p align="center">
  A MIPS simulator developed in <strong>C#</strong> with a <strong>WPF</strong> graphical user interface, inspired by the <strong>MARS (MIPS Assembler and Runtime Simulator)</strong>. Built to make learning and visualizing how the MIPS architecture works practical and didactic.
</p>

<p align="center">
  <a href="README.pt-BR.md">🇧🇷 Read in Portuguese</a>
</p>

---

## Features

- Intuitive and modern graphical interface built with WPF
- Assembly and simulation of MIPS instructions
- Support for a subset of MIPS instructions (such as `add`, `sub`, `lw`, `sw`, etc.)
- Real-time visualization of registers and memory
- Step-by-step (`step`) and continuous (`run`) execution modes
- Highlighting of the currently executing instruction
- Execution logs and user-friendly error messages

---

## Technologies Used

- **Language:** C#
- **Framework:** .NET (WPF)
- **IDE:** Visual Studio

---

## Screenshots and GIFs

### Simulation

*Simulator interface overview*  
![Initial Simulator](ImagesMIPS/MIPS-1.png)

*Loaded text data*  
![dados.txt](ImagesMIPS/MIPS-2.png)

*Registers visualization*  
![Simulation](ImagesMIPS/MIPS-3.png)

---

### Animations (GIFs)

*Loaded text data*  
![dados.txt](ImagesMIPS/MIPS-4.gif)

*Clock cycle updates*  
![Clock](ImagesMIPS/MIPS-5.gif)

*Memory visualization*  
![Memory Simulation](ImagesMIPS/MIPS-6.gif)

---

## Project Structure

The project is divided into two main parts:
- **Graphical Interface (WPF):** Responsible for visually and interactively displaying the simulation.
- **Simulator Logic:** Contains the internal implementation of the MIPS architecture (registers, memory, instructions, etc.).

---

## How to Run the Project

### Prerequisites
- [.NET SDK](https://dotnet.microsoft.com/download) installed
- [Visual Studio](https://visualstudio.microsoft.com/) (recommended for WPF applications on Windows)

### Steps
1. Clone this repository:
   ```bash
   git clone [https://github.com/CarolineGrizante/SimulatorMIPS-csharp.git](https://github.com/CarolineGrizante/SimulatorMIPS-csharp.git)
   ```
2. Navigate to the project folder:
   ```bash
   cd SimulatorMIPS-csharp
   ```
3. Open the `.sln` file in **Visual Studio** and press `F5` to build and run the project.
   *(Or run `dotnet run` inside the specific project directory if using the CLI.)*

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
