
<h1 align="center">🌙 LunaOS</h1>

<div align="center">

<div align="center">
  <img
    width="280"
    src="https://github.com/user-attachments/assets/b2c7ecec-8f57-4af2-9da7-f291d9218aa0"
    alt="LunaOS"
  />


  <!-- Logo animada -->
  <img
    width="280"
    src="./assets/luna-logo.gif"
    alt="LunaOS"
  />

  <!-- Texto animado -->
  <img
    src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&size=14&duration=3000&pause=1000&color=00DCC0&center=true&vCenter=true&width=435&lines=Desenvolvimento+independente;Arquitetura+ARM64;Constru%C3%ADdo+do+zero;C%2B%2B+%7C+Assembly"
    alt="LunaOS typing animation"
  />

  <br><br>

<img src="https://img.shields.io/badge/RASPBARRY-EXPERIMENTAL-00DCC0?style=for-the-badge" />
  <img src="https://img.shields.io/badge/LANG-C++%20%7C%20ASM-00DCC0?style=for-the-badge" />


  <br><br>

  <a href="#visão-geral">Visão geral</a> •
  <a href="#arquitetura">Arquitetura</a> •
  <a href="#desenvolvimento">Desenvolvimento</a> •
  <a href="#downloads">Downloads</a>

</div>

---
✦ Visão geral

O kernel Luna é o coração desenvolvido para arquiteturas ARM de 64 bits (AArch64), ele gerenciar os recursos de hardware, controlar os componentes fundamentais do sistema e fornecer os serviços essenciais para a execução de sistemas operacionais em raspbarry pi.

O projeto busca construir uma infraestrutura própria de baixo nível, com gerenciamento de memória, processos, interrupções, dispositivos, armazenamento e comunicação, operando diretamente sobre o hardware, sem depender de kernels existentes como Linux ou Unix.

O objetivo é levar esse projeto pessoal pra vida toda e manter sempre em constante evolução. 

✦ Observação: Todo o código-fonte do LunaOS é desenvolvido manualmente, sem utilização de inteligência artificial para geração de código. Ferramentas de IA podem ser utilizadas exclusivamente como material de consulta e apoio aos estudos, mantendo a implementação, as decisões técnicas e o desenvolvimento sob responsabilidade humana.

## ⚙ Arquitetura

| Plataforma | Arquitetura | Estado |
|:--|:--:|:--|
| Raspberry Pi 4 | `AArch64` | Desenvolvimento inicial |

## ⌘ Tecnologias

<div align="center">
  <img src="https://img.shields.io/badge/C++-00599C?style=flat-square&logo=c++&logoColor=white" />
  <img src="https://img.shields.io/badge/Assembly-525252?style=flat-square" />
  <img src="https://img.shields.io/badge/GCC-555555?style=flat-square&logo=gnu&logoColor=white" />
  <img src="https://img.shields.io/badge/QEMU-FF6600?style=flat-square" />
  <img src="https://img.shields.io/badge/GDB-008080?style=flat-square" />
</div>

## ◈ Desenvolvimento

<details>
<summary><b>Infraestrutura ARM64</b></summary>

- [x] Toolchain AArch64
- [x] Entry point em Assembly
- [x] Linker script inicial
- [x] Geração de ELF
- [x] Geração de `kernel8.img`
- [ ] Inicialização do Raspberry Pi 4
- [ ] Preparação do ambiente de execução do kernel

</details>

<details>
<summary><b>Próximos marcos</b></summary>

- [ ] Inicialização da arquitetura
- [ ] Runtime C++
- [ ] Gerenciamento de memória
- [ ] Interrupções
- [ ] Drivers
- [ ] Terminal e shell
- [ ] Sistema de arquivos
- [ ] Multitarefa
- [ ] Rede

</details>

## ↓ Downloads

<div align="center">
  <h3>Em desenvolvimento</h3>
  Ainda não existem versões públicas disponíveis.

  <br><br>

  <a href="../../releases">
    <img src="https://img.shields.io/badge/RELEASES-EM%20BREVE-00DCC0?style=for-the-badge&logo=github" />
  </a>
</div>

## Licença

As licenças do código-fonte e da identidade visual serão definidas separadamente.

---

<div align="center">
  <h3>🌙 LUNAOS</h3>
  <i>Independent. Modular. Evolving.</i>
  <br><br>
  <sub>Um sistema operacional em constante evolução.</sub>
</div>
