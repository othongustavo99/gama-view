<div align="center">

# GAMA | AI Workspace

### Um assistente inteligente. Múltiplos modelos. Um ambiente integrado de trabalho e criação.

**Aplicação autoral de inteligência artificial, desenvolvida de ponta a ponta com Flutter e FastAPI.**

[![Status](https://img.shields.io/badge/Status-Em%20evolu%C3%A7%C3%A3o-FF8C42?style=flat-square)](#evolução-do-produto)
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Railway](https://img.shields.io/badge/Railway-131415?style=flat-square&logo=railway&logoColor=white)

[Produto](#sobre-a-gama) · [Demonstração](#demonstração) · [Recursos](#funcionalidades) · [Arquitetura](#arquitetura) · [Engenharia](#desafios-de-engenharia) · [Autor](#desenvolvimento)

<br>

<img src="assets/screenshots/image7.jpeg" width="220" alt="Tela inicial da Gama" /> &nbsp;
<img src="assets/screenshots/image1.jpeg" width="220" alt="Tema Cyberpunk da Gama" /> &nbsp;
<img src="assets/screenshots/image6.jpeg" width="220" alt="Oficina multimodal da Gama" />

*Conversação, personalização e criação multimodal em um único aplicativo.*

**Desenvolvido por [@othongustavo99](https://github.com/othongustavo99) · [Frequência40](https://frequencia40.com.br)**

</div>

---

## Sobre a Gama

A **Gama** (Gamma na interface do aplicativo) é um projeto autoral de software que reúne conversação com inteligência artificial, pesquisa, análise de documentos e código, geração de entregáveis e criação de mídia em uma experiência integrada.

O projeto explora a construção de um produto de IA para além de uma interface de chat: inclui um backend próprio para orquestração de modelos e ferramentas, gestão de contexto e memória, persistência de conversas, autenticação, processamento de arquivos e acompanhamento de tarefas de longa duração.

| Dimensão | Implementação |
| :--- | :--- |
| Produto | Assistente de IA e workspace multimodal |
| Desenvolvimento | Full stack · Mobile · Desktop · Backend de IA |
| Plataformas de foco | Android e Windows |
| Inferência de linguagem | OpenRouter e Ollama |
| Infraestrutura | Docker Compose e configuração para Railway |
| Status | Aplicação funcional em evolução contínua |

> Este repositório apresenta o produto e sua engenharia para fins de portfólio. O código-fonte e as configurações internas são mantidos separadamente.

## Demonstração

<div align="center">
  <img src="assets/gifs/demo.gif" width="300" alt="Demonstração animada da interface, resposta de código e Oficina da Gama" />
  <p><em>Trechos da aplicação em funcionamento: abertura, conversação, código e Oficina.</em></p>
</div>

## Funcionalidades

| Área | Recursos implementados no projeto |
| :--- | :--- |
| **Assistente conversacional** | Respostas em streaming, histórico, rascunhos, edição de mensagens, variantes e cancelamento. |
| **Integração com LLMs** | Backend com seleção de provedores OpenRouter e Ollama, orçamento de contexto e recomposição do histórico. |
| **Pesquisa e memória** | Busca web, fontes, chamadas de ferramentas, memória estruturada e preferências. |
| **Oficina de programação** | Ingestão de código, ZIP e GitHub; pesquisa no projeto, análise de arquivos e geração de entregáveis. |
| **Documentos** | Leitura de PDF e DOCX, OCR, geração de arquivos e acompanhamento de tarefas. |
| **Imagens** | Criação e edição por prompt, múltiplas referências, estilos, proporções, variações, comparação antes/depois e acesso ao prompt utilizado. |
| **Vídeos** | Fluxos de geração, acompanhamento de tarefas e recuperação de entregas de mídia. |
| **Voz e acessibilidade** | Ditado, leitura de respostas, fala ao vivo, escala de texto e opção de movimento reduzido. |
| **Conta e organização** | Autenticação Google, histórico por conta, biblioteca, agendamentos e configurações de privacidade. |
| **Operação e produto** | Recursos de cotas, registro de consumo, integração Google Play, métricas, sondas de saúde e backup criptografado. |

A disponibilidade de cada recurso depende da configuração do backend, do provedor, da plataforma e da homologação correspondente. A presença de integrações comerciais no código não implica lançamento público ou usuários pagantes.

## Interface e experiência do usuário

### Conversação e assistência técnica

<div align="center">
  <table>
    <tr>
      <td align="center"><img src="assets/screenshots/image7.jpeg" width="220" alt="Início de conversa" /><br><sub>Nova conversa</sub></td>
      <td align="center"><img src="assets/screenshots/image9.jpeg" width="220" alt="Exemplo de resposta textual" /><br><sub>Resposta estruturada</sub></td>
      <td align="center"><img src="assets/screenshots/image12.jpeg" width="220" alt="Resposta com código Dart e destaque de sintaxe" /><br><sub>Assistência em programação</sub></td>
    </tr>
  </table>
</div>

Respostas com Markdown e blocos de código destacados, ações de interação e continuidade das conversas em um histórico navegável.

### Oficina e criação multimodal

<div align="center">
  <table>
    <tr>
      <td align="center"><img src="assets/screenshots/image6.jpeg" width="220" alt="Oficina de criação" /><br><sub>Central de criação</sub></td>
      <td align="center"><img src="assets/screenshots/image3.jpeg" width="220" alt="Oficina de imagem" /><br><sub>Criação de imagens</sub></td>
      <td align="center"><img src="assets/screenshots/image4.jpeg" width="220" alt="Navegação no tema Cyberpunk" /><br><sub>Navegação e ferramentas</sub></td>
    </tr>
  </table>
</div>

A Oficina organiza tarefas de criação e desenvolvimento em fluxos próprios, integrando referências, arquivos, modelos e entregáveis.

### Identidade visual e personalização

<div align="center">
  <table>
    <tr>
      <td align="center"><img src="assets/screenshots/image1.jpeg" width="220" alt="Tema Cyberpunk" /><br><sub>Identidade Cyberpunk</sub></td>
      <td align="center"><img src="assets/screenshots/image5.jpeg" width="220" alt="Configurações no tema Cyberpunk" /><br><sub>Configurações de aparência</sub></td>
      <td align="center"><img src="assets/screenshots/image10.jpeg" width="220" alt="Configurações no tema escuro" /><br><sub>Preferências do usuário</sub></td>
    </tr>
  </table>
  <table>
    <tr>
      <td align="center"><img src="assets/screenshots/image2.jpeg" width="220" alt="Tela de inicialização da Gamma" /><br><sub>Inicialização</sub></td>
      <td align="center"><img src="assets/screenshots/image8.jpeg" width="220" alt="Menu lateral no tema escuro" /><br><sub>Menu e organização</sub></td>
    </tr>
  </table>
</div>

*Capturas da aplicação real em Android. Títulos de conversas foram ocultados nas telas de navegação para preservar a privacidade.*

## Arquitetura

A Gama utiliza separação entre o cliente multiplataforma, a API de aplicação e os provedores de inferência. O backend concentra a orquestração de ferramentas, regras de negócio e processamento de conteúdo, sem acoplar a interface diretamente a um único LLM.

```mermaid
flowchart TD
    U[Usuário] --> F[Flutter / Dart]
    F <--> L[(Hive / preferências locais)]
    F <-->|HTTP e streaming| A[FastAPI / Python]
    A --> I[Identidade e controle de acesso]
    A --> O[Orquestração de IA]
    A <--> S[(Persistência e estado de tarefas)]
    O --> R[OpenRouter]
    O --> M[Ollama]
    O --> T[Ferramentas e pesquisa]
    T --> D[Documentos e análise de código]
    T --> V[Imagens e vídeos]
```

*Visão lógica simplificada dos componentes, não um diagrama de uma instalação específica.*

### Stack tecnológica

| Camada | Tecnologias e práticas |
| :--- | :--- |
| Interface | Flutter, Dart, Material, Provider |
| Comunicação | Dio, HTTP, APIs REST, streaming de eventos |
| Backend | Python, FastAPI, Uvicorn, Pydantic, HTTPX |
| IA | OpenRouter, Ollama, ferramentas, contexto e memória |
| Persistência | Hive no cliente, SQLite em componentes de tarefas e consumo, armazenamento no backend |
| Identidade | Google OAuth, validação de identidade e armazenamento seguro no cliente |
| Processamento | PyMuPDF, pypdf, Pillow, OCR, ReportLab e openpyxl |
| Infraestrutura | Docker, Docker Compose, Railway, GitHub Actions |
| Qualidade | Flutter Test, pytest, análise estática e validação automatizada |

### Organização do código-fonte

```text
gama/                         # Repositório de desenvolvimento (privado)
├── lib/
│   ├── core/                 # Configuração e lógica compartilhada
│   ├── models/               # Modelos da aplicação
│   ├── screens/              # Telas e fluxos de navegação
│   ├── services/             # API, autenticação e persistência
│   └── widgets/              # Componentes reutilizáveis
├── backend/
│   ├── app/core/             # Orquestração, ferramentas e regras de negócio
│   ├── app/routes/           # Endpoints da API
│   ├── scripts/              # Ferramentas operacionais
│   └── tests/                # Testes do backend
├── test/                     # Testes Flutter
├── android/ e windows/        # Integração com plataformas
├── .github/workflows/        # Validação automatizada
└── docker-compose.yml        # Infraestrutura de desenvolvimento
```

## Desafios de engenharia

| Desafio | Abordagem no projeto |
| :--- | :--- |
| **Independência de provedor** | Separação entre a API de aplicação e os provedores de modelos, permitindo configurar diferentes ambientes de inferência. |
| **Experiência de chat responsiva** | Streaming de respostas e eventos, cancelamento, progresso de tarefas e tratamento de estado na interface. |
| **Continuidade entre sessões** | Histórico local, sincronização por revisão, recomposição de contexto e memória estruturada. |
| **Processamento multimodal** | Pipelines específicos para documentos, código, imagens e vídeos, com tratamento de anexos e recuperação de entregáveis. |
| **Confiabilidade da mídia** | Normalização de referências e proporções, tratamento de erros transitórios, associação de artefatos à conversa e acompanhamento de tarefas. |
| **Segurança e controle operacional** | Autenticação Google, separação por conta, controle de acesso, cotas, registro de consumo e configuração de produção. |
| **Manutenção multiplataforma** | Componentização Flutter, testes de interface, testes de API e validação automatizada em Linux e Windows. |

O desenvolvimento envolve decisões de arquitetura, integração de serviços externos, tratamento de falhas e evolução de funcionalidades sem perder a continuidade da experiência do usuário.

## Evolução do produto

A Gama está em desenvolvimento ativo. A base atual integra modelos de linguagem via OpenRouter ou Ollama e dispõe de ferramentas de criação e processamento multimodal. A evolução prioriza robustez da sincronização, confiabilidade das tarefas, segurança por conta e refinamento da experiência multiplataforma.

O suporte a inferência local de linguagem por Ollama é distinto da execução local de modelos generativos de imagem e vídeo. A expansão do **Studio Desktop com geração de mídia offline** é uma frente de evolução, não uma funcionalidade apresentada como concluída.

## Desenvolvimento

**[@othongustavo99](https://github.com/othongustavo99)** · Desenvolvedor responsável pelo projeto.

A Gama demonstra experiência prática na construção de um produto de software com integração de inteligência artificial: desde a concepção da interface e organização do código até o desenvolvimento da API, integração de modelos, armazenamento, testes e infraestrutura de implantação.

**Competências aplicadas:** desenvolvimento full stack, engenharia de software, APIs REST, integração de LLMs, sistemas multimodais, desenvolvimento mobile e desktop, automação de testes e implantação em nuvem.

---

<div align="center">

**GAMA · AI Workspace**

Uma aplicação autoral em evolução.

[GitHub do desenvolvedor](https://github.com/othongustavo99) · [Frequência40](https://frequencia40.com.br)

*Programando o futuro.*

</div>
