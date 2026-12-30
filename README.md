# 🌙 LunaOS

<div align="center">

  <img
  width="340"
  alt="LunaOS"
  src="https://github.com/user-attachments/assets/1cd5b2c6-2504-4509-9591-8e3e2bc5727a"
/>

<br><br>

<img src="https://img.shields.io/badge/Kernel-Luna-00DCC0?style=for-the-badge" />
<img src="https://img.shields.io/badge/LANG-C%20%7C%20ASM-00DCC0?style=for-the-badge" />

</div>

---

## ✦ Visão geral

O **Luna Kernel** é o coração do LunaOS. Sua responsabilidade é gerenciar os recursos de hardware e controlar os componentes fundamentais do sistema, incluindo memória, processos, interrupções, dispositivos, armazenamento e comunicação.

Desenvolvido para operar diretamente sobre o hardware, o Luna terá seu próprio núcleo, sem depender de kernels existentes, como Linux ou Unix.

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

O Luna é um projeto pessoal de longo prazo, criado com o propósito de estudar, experimentar e construir um sistema operacional próprio.

Não existe uma data definida para sua conclusão. A intenção é mantê-lo em constante evolução, acompanhando novas ideias, aprendizados e possibilidades técnicas.

## ✦ Princípios de desenvolvimento

Todo o código-fonte do LunaOS é desenvolvido manualmente, sem utilização de inteligência artificial para geração de código.

Ferramentas de inteligência artificial podem ser utilizadas exclusivamente como material de consulta e apoio aos estudos. A implementação, as decisões técnicas e o desenvolvimento permanecem sob responsabilidade humana.

---

## ⚙ Arquitetura

| Plataforma | Arquitetura | Estado |
|:--|:--:|:--|
| PC | `x86_64` | Desenvolvimento inicial |
| Raspberry Pi | `AArch64` | Planejado |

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
Kernel-luna/
├── arch/
│   └── x86_64/
│       ├── cpu/
│       ├── interrupts/
│       └── memory/
├── boot/
│   ├── limine/
│   │   ├── BOOTX64.EFI
│   │   └── limine-uefi-cd.bin
│   └── limine.conf
├── build/
├── docs/
├── drivers/
│   └── keyboard/
│       └── keyboard.c
├── include/
│   ├── arch/
│   ├── drivers/
│   │   └── keyboard.h
│   ├── kernel/
│   └── limine.h
├── kernel/
│   ├── luna.c
│   └── panic.c
├── lib/
├── linker/
├── mm/
├── Makefile
└── README.md
```

### Organização dos diretórios

| Diretório | Responsabilidade |
|:--|:--|
| `arch/x86_64/` | Código específico da arquitetura |
| `boot/` | Inicialização e arquivos do Limine |
| `build/` | Arquivos gerados durante a compilação |
| `docs/` | Documentação técnica |
| `drivers/` | Drivers de dispositivos |
| `include/` | Cabeçalhos e interfaces |
| `kernel/` | Núcleo do Luna |
| `lib/` | Bibliotecas próprias |
| `linker/` | Scripts de linkedição |
| `mm/` | Gerenciamento de memória |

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
