# 🌙 LunaOS

<div align="center">

  <img
  width="340"
  alt="LunaOS"
  src="https://github.com/user-attachments/assets/7512a89f-6ac1-4a80-af0e-17b906e5e097"
/>

<br>

<img src="https://img.shields.io/badge/Kernel-Luna-00DCC0?style=for-the-badge" />
<img src="https://img.shields.io/badge/LANG-C%20%7C%20ASM-00DCC0?style=for-the-badge" />

</div>

---

## ✦ Visão geral

O **Kernel Luna** é o coração do sistema operacional LunaOS. Sua responsabilidade é gerenciar os recursos de hardware e controlar os componentes fundamentais do sistema,
incluindo memória, processos, interrupções, dispositivos, armazenamento e comunicação.

Desenvolvido para operar diretamente sobre o hardware da raspbarry pi e orange pi, o Luna terá seu próprio núcleo focado em arquitetura ARM (AARCH64), sem depender de kernels existentes, como Linux ou Unix.

## ✦ Ecossistema Luna

O LunaOS será construído sobre um ecossistema próprio de software, desenvolvido especificamente para suas necessidades e arquitetura.

Cada componente oficial será projetado para funcionar nativamente dentro da plataforma:

- **LunaLib:** bibliotecas próprias em C para o kernel.
- **LunaDrivers:** drivers e gerenciamento de dispositivos.
- **LunaFS:** sistema de arquivos.
- **LunaShell:** shell e ferramentas de sistema.
- **LunaGUI:** interface gráfica e componentes visuais próprios.

O objetivo é construir uma família de tecnologias com identidade própria, seguindo interfaces e padrões definidos pelo projeto, garantindo integração, manutenção e evolução de todo o ecossistema.

## ✦ Filosofia do projeto

O Luna é um projeto pessoal de longo prazo, criado com o propósito de estudar, experimentar e construir um sistema operacional próprio ao longo de anos.

Não existe uma data definida para sua conclusão. A intenção é mantê-lo em constante evolução, acompanhando novas ideias, aprendizados e possibilidades técnicas.

## ✦ Princípios de desenvolvimento

Todo o código-fonte do LunaOS é desenvolvido manualmente, sem utilização de inteligência artificial para geração de código.

Ferramentas de inteligência artificial podem ser utilizadas exclusivamente como material de consulta e apoio aos estudos. A implementação, as decisões técnicas e o desenvolvimento permanecem sob responsabilidade humana.

---

## ⚙ Arquitetura

| Plataforma | Arquitetura | Estado |
|:--|:--:|:--|
| Raspberry Pi | `AArch64` | Desenvolvimento inicial |
| PC | `x86_64` | ambiente planejado |

## ⌘ Tecnologias

<div align="center">

<img src="https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white" />
<img src="https://img.shields.io/badge/Assembly-525252?style=flat-square" />
<img src="https://img.shields.io/badge/GCC-555555?style=flat-square&logo=gnu&logoColor=white" />
<img src="https://img.shields.io/badge/QEMU-FF6600?style=flat-square" />
<img src="https://img.shields.io/badge/GDB-008080?style=flat-square" />

</div>

---

## 📁 Estrutura do projeto

```text
LunaOS/
│
├── arch/
│   └── aarch64/
│       └── boot.S
│
├── assets/
│   └── lunaOS.png
│
├── boot/
│   
│
├── build/
│   ├── boot.o
│   └── kernel8.elf
│
├── drivers/
│   ├── keyboard.c
│  
│
├── include/
│   ├── arch/
│   ├── kernel/
│   └── drivers/
│           └──  keyboard.h
│
├── kernel/
│   └── luna.c
│
├── linker/
│   └── linker.ld
│
├── platform/
│   └── raspberrypi/
│       ├── pi3/
│       ├── pi4/
│       └── pi5/
│
├── Makefile
│
└── kernel8.img
```

### Organização dos diretórios

| Diretório | Responsabilidade |
|:--|:--|
| `arch/aarch64/` | Código específico da arquitetura ARM64 (AArch64) |
| `assets/` | Recursos visuais do projeto |
| `boot/` | Arquivos e configurações relacionados ao processo de boot de inicialização |
| `build/` | Arquivos gerados durante a compilação |
| `docs/` | Documentação técnica |
| `drivers/` | Drivers de dispositivos |
| `include/` | Cabeçalhos e interfaces |
| `kernel/` | Núcleo do Luna Kernel |
| `lib/` | Bibliotecas próprias do kernel |
| `linker/` | Scripts de linkedição |
| `mm/` | Gerenciamento de memória |
| `platform/raspberrypi/pi3/` | Suporte específico à Raspberry Pi 3 |
| `platform/raspberrypi/pi4/` | Suporte específico à Raspberry Pi 4 |
| `platform/raspberrypi/pi5/` | Suporte específico à Raspberry Pi 5 |
---

## ◈ Desenvolvimento

<details>
<summary><b>Infraestrutura x86_64</b></summary>

- [x] Estrutura inicial do projeto
- [x] Preparação inicial da toolchain Limine
- [x] Compilação do Limine v12
- [x] Cópia dos arquivos UEFI do Limine
- [x] Inclusão do cabeçalho do protocolo Limine
- [ ] Configuração da toolchain de compilação do kernel
- [ ] Configuração do ambiente de boot
- [ ] Entry point em Assembly
- [ ] Linker script
- [ ] Primeiro carregamento do kernel
- [ ] Inicialização do ambiente C

</details>

<details>
<summary><b>Próximos marcos</b></summary>

- [ ] Inicialização da arquitetura
- [ ] Gerenciamento de memória
- [ ] Interrupções
- [ ] Drivers
- [ ] Terminal e shell
- [ ] Sistema de arquivos
- [ ] Multitarefa
- [ ] Rede

</details>

---

## ↓ Downloads

<div align="center">

### Em desenvolvimento

Ainda não existem versões públicas disponíveis.

<br><br>

<a href="../../releases">
<img src="https://img.shields.io/badge/RELEASES-EM%20BREVE-00DCC0?style=for-the-badge&logo=github" />
</a>

</div>

## Licença

A licença do projeto será definida futuramente.

---

<div align="center">

### 🌙 LUNAOS

*Independent. Modular. Evolving.*

<br>

<sub>Um sistema operacional em constante evolução.</sub>

</div>
