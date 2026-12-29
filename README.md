<h1 align="center">🌙 LunaOS</h1>

<div align="center">
  <img
    width="280"
    src="https://github.com/user-attachments/assets/b2c7ecec-8f57-4af2-9da7-f291d9218aa0"
    alt="LunaOS"
  />

  <h3>Um sistema operacional independente.</h3>
  <p>Construído do zero. Projetado para evoluir.</p>

  <img src="https://img.shields.io/badge/RASPBARRY-EXPERIMENTAL-00DCC0?style=for-the-badge" />
  <img src="https://img.shields.io/badge/ARCH-x86_64 | AArch64-00DCC0?style=for-the-badge" />
  <img src="https://img.shields.io/badge/LANG-C%20%7C%20ASM-00DCC0?style=for-the-badge" />

  <br><br>

  <a href="#visão-geral">Visão geral</a> •
  <a href="#arquitetura">Arquitetura</a> •
  <a href="#desenvolvimento">Desenvolvimento</a> •
  <a href="#downloads">Downloads</a>
</div>

---

## ✦ Visão geral

O **LunaOS** é um sistema operacional independente em desenvolvimento, com kernel próprio e arquitetura multiplataforma.

Projetado para operar diretamente sobre o hardware, busca construir sua própria infraestrutura para gerenciamento de memória, processos, dispositivos, armazenamento e comunicação.

## ⚙ Arquitetura

| Plataforma | Arquitetura | Estado |
|:--|:--:|:--|
| PC / Desktop | `x86_64` | Planejada |
| Raspberry Pi 4 | `AArch64` | Desenvolvimento inicial |

## ⌘ Tecnologias

<div align="center">
  <img src="https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white" />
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
- [ ] Runtime C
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
