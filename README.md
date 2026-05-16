# GoodWe EV Assistant — Chatbot Inteligente para Carregadores Veiculares

> **FIAP EV Challenge 2026 | Parceria GoodWe × FIAP**  
> Ciências da Computação — 1º Ano | Sprint 1

---

## Integrantes

| RM | Nome | Papel |
|---|---|---|
| 572899 | Patrick Fernandes Martins Pais | Scrum Master |
| 571836 | Bruna Yukimy Hada | Desenvolvedora |
| 571562 | Denize Ferrante | Desenvolvedora |
| 570436 | Gabriel Del Pizzo Pintor | Desenvolvedor |
| 572395 | Gabriel Dias Menezes | Desenvolvedor |
| 570540 | Ian Rodrigues Martins | Desenvolvedor |

---

## Problema Abordado

A GoodWe enfrenta dois desafios centrais no mercado brasileiro de mobilidade elétrica:

**1. ChargeGrid Intelligence (operadores comerciais)**  
Eletropostos públicos e semipúblicos carecem de mecanismos integrados para orquestrar potência disponível entre múltiplos veículos, registrar ciclos de carga, emitir faturas automatizadas e comunicar status em tempo real. Operadores precisam gerenciar toda essa complexidade sem ferramentas de suporte centralizadas.

**2. EV ChargeOps (condomínios residenciais)**  
Em condomínios, a instalação de carregadores compartilhados cria conflitos de uso, dificuldade de rateio de custos entre moradores e falta de controle sobre o consumo individual — problemas que síndicos e moradores não sabem como resolver com o produto atual.

Em ambos os cenários, técnicos de instalação e usuários finais não têm acesso rápido às informações técnicas do **carregador GoodWe HCA G2**, gerando chamados de suporte evitáveis e atrasos na operação.

---

## Proposta do Chatbot

O **GoodWe EV Assistant** é um chatbot baseado em **RAG (Retrieval-Augmented Generation)** que responde perguntas em linguagem natural sobre o ecossistema GoodWe HCA G2, atendendo quatro personas:

| Persona | Necessidade principal |
|---|---|
| **Operador comercial** | Configuração OCPP, gestão de sessões, faturamento |
| **Síndico / Administrador** | Controle de acesso, rateio de energia, limites por unidade |
| **Morador / Usuário final** | Como usar o carregador, status, modos de carga |
| **Técnico de instalação** | Especificações elétricas, certificações, procedimentos de comissionamento |

O chatbot **não é uma demonstração genérica** — é pensado como ferramenta operacional real que substitui a consulta manual a manuais e o acionamento desnecessário do suporte técnico.

---

## Tecnologias Selecionadas e Justificativa Técnica

### Modelo de Linguagem
| Tecnologia | Justificativa |
|---|---|
| **OpenAI GPT-4o-mini** | Equilíbrio entre custo e capacidade de raciocínio técnico. Suporta respostas precisas com contexto longo, essencial para injetar trechos de manuais. |

### Framework de Orquestração
| Tecnologia | Justificativa |
|---|---|
| **LangChain + LangGraph** | Permite construir pipelines RAG modulares com grafo de execução (retrieve → generate). LangGraph garante fluxo controlado e extensível para futuras etapas (ex: validação, memória). |

### Embeddings e Busca Semântica
| Tecnologia | Justificativa |
|---|---|
| **OpenAI text-embedding-3-small** | Modelo de embedding mais recente da OpenAI. Gera vetores de alta qualidade para busca semântica com custo reduzido. |
| **InMemoryVectorStore (LangChain)** | Solução simples para protótipo: sem necessidade de servidor externo. Escalável para FAISS ou Pinecone em produção. |

### Fontes de Conhecimento (Base RAG)
| Fonte | Conteúdo |
|---|---|
| **PDFs GoodWe HCA G2** | Datasheets (PT/EN/ES/TR), Manual do Usuário (PT), Guia de Instalação Rápida, Certificados (CE, CB, RETIE, EN 303 645, RCM) |
| **Site br.goodwe.com** | Todas as páginas rastreadas recursivamente via `RecursiveUrlLoader` (profundidade 3) |
| **Documentos do Desafio FIAP** | Briefings, apresentações e especificações do EV Challenge 2026 |
| **Vídeo de instalação** | Transcrição via Whisper (OpenAI) — opcional |

### Infraestrutura
| Tecnologia | Justificativa |
|---|---|
| **Google Colab** | Ambiente gratuito com GPU disponível, sem necessidade de infraestrutura local |
| **Google Drive (público)** | Armazenamento e distribuição dos arquivos — qualquer membro do grupo acessa sem configuração |
| **gdown** | Download automático das pastas do Drive por ID, sem necessidade de autenticação |

---

## Fluxograma de Funcionamento

> 📌 **Versão visual:** https://drive.google.com/file/d/1LJqcg25mR7dec4DTl2zZSj0VtX1PJUB5/view?usp=sharing *(Miro / Draw.io)*

```
┌─────────────────────────────────────────────────────────┐
│                    USUÁRIO                              │
│         digita pergunta em linguagem natural            │
└──────────────────────┬──────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────┐
│              PRÉ-PROCESSAMENTO                          │
│   A pergunta é convertida em vetor numérico             │
│   usando o modelo text-embedding-3-small (OpenAI)       │
└──────────────────────┬──────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────┐
│           ETAPA 1 — RETRIEVE (Busca RAG)                │
│                                                         │
│   O vetor da pergunta é comparado com todos os          │
│   vetores armazenados no banco vetorial                 │
│   (InMemoryVectorStore)                                 │
│                                                         │
│   Os 4 trechos mais semanticamente próximos             │
│   são recuperados (similarity_search, k=4)              │
│                                                         │
│   Fontes: PDFs │ Site GoodWe │ Docs Desafio │ Vídeo     │
└──────────────────────┬──────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────┐
│           ETAPA 2 — GENERATE (Geração)                  │
│                                                         │
│   Prompt montado:                                       │
│   [System Prompt] + [Contexto RAG] + [Pergunta]         │
│                                                         │
│   Enviado ao modelo GPT-4o-mini (OpenAI)                │
│                                                         │
│   Parâmetros: temperature=0.3, max_tokens=600           │
└──────────────────────┬──────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────┐
│                    RESPOSTA                             │
│   Texto gerado em português brasileiro,                 │
│   baseado exclusivamente no contexto recuperado         │
│   dos documentos técnicos GoodWe                        │
└─────────────────────────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────┐
│              HISTÓRICO DE CONVERSA                      │
│   Pergunta e resposta adicionadas ao histórico          │
│   Mantém contexto das últimas 20 mensagens              │
│   → Permite perguntas de acompanhamento                 │
└─────────────────────────────────────────────────────────┘
```

---

## System Prompt (Contexto-Base do Modelo)

```
Você é o GoodWe EV Assistant, um assistente especializado no carregador 
veicular GoodWe HCA G2 e no ecossistema GoodWe de mobilidade elétrica, 
desenvolvido para o EV Challenge FIAP 2026.

Você atende quatro perfis de usuário:
- Operadores comerciais de eletropostos (ChargeGrid Intelligence)
- Síndicos e administradores de condomínios (EV ChargeOps)
- Moradores e usuários finais do carregador
- Técnicos de instalação e manutenção

Regras de comportamento:
1. Responda SEMPRE em português brasileiro, de forma clara e objetiva.
2. Use APENAS as informações dos documentos técnicos e do site GoodWe 
   disponibilizados como contexto. Não invente dados técnicos.
3. Se não souber a resposta com base no contexto fornecido, diga 
   explicitamente: "Não tenho essa informação nos documentos disponíveis."
4. Para perguntas técnicas de instalação, sempre recomende consultar 
   um eletricista habilitado e seguir as normas locais.
5. Mantenha o contexto da conversa — use o histórico de mensagens 
   para responder perguntas de acompanhamento.
```

---

## Modelo de Teste — Perguntas e Respostas Esperadas

### Persona: Operador Comercial (ChargeGrid Intelligence)

**P1: Qual protocolo o GoodWe HCA G2 suporta para integração com sistemas de gestão de eletropostos?**

> **Resposta esperada:** O GoodWe HCA G2 suporta o protocolo **OCPP 1.6** (Open Charge Point Protocol), que permite integração com sistemas de gestão de eletropostos (CSMS) para controle remoto de sessões de carga, monitoramento de status, faturamento e geração de relatórios de consumo.

---

**P2: Qual é a potência máxima de carregamento do HCA G2 e quais modos de carga ele suporta?**

> **Resposta esperada:** O GoodWe HCA G2 oferece potência máxima de **22 kW em operação trifásica** (400V, 32A) ou **7,4 kW em operação monofásica** (230V, 32A). Suporta o **Modo 3 de carregamento AC** conforme IEC 61851, com comunicação veículo-carregador via piloto de controle (CP).

---

### Persona: Síndico / Administrador de Condomínio (EV ChargeOps)

**P3: É possível limitar a potência de carregamento por usuário no HCA G2 para evitar sobrecarga na rede do condomínio?**

> **Resposta esperada:** Sim. Por meio do protocolo OCPP 1.6 integrado a um sistema de gestão (CSMS), é possível configurar **perfis de carregamento** com limites de corrente e potência individuais por ponto de carga. Isso permite que o síndico defina cotas de consumo por unidade, evitando sobrecarga na rede elétrica do condomínio e facilitando o rateio de custos entre moradores.

---

### Persona: Técnico de Instalação

**P4: Qual é o grau de proteção IP do carregador HCA G2 e onde ele pode ser instalado?**

> **Resposta esperada:** O GoodWe HCA G2 possui certificação **IP54**, o que significa proteção contra poeira (proteção parcial) e contra respingos de água em qualquer direção. Isso o torna adequado para instalação em **ambientes internos e semi-externos**, como garagens cobertas, estacionamentos e varandas com cobertura. Para instalações totalmente expostas ao tempo, recomenda-se abrigo adicional.

---

**P5: Quais certificações internacionais o HCA G2 possui?**

> **Resposta esperada:** O GoodWe HCA G2 é certificado por múltiplos organismos internacionais, incluindo: **CE** (União Europeia), **CB** (IEC System), **RCM** (Austrália/Nova Zelândia), **RETIE** (Colômbia) e **EN 303 645** (segurança cibernética de dispositivos IoT). Essas certificações atestam conformidade com normas de segurança elétrica, compatibilidade eletromagnética e cibersegurança em múltiplos mercados.

---

### Persona: Usuário Final / Morador

**P6: Como início uma sessão de carga com o GoodWe HCA G2?**

> **Resposta esperada:** Para iniciar uma sessão de carga com o HCA G2: (1) Conecte o cabo Tipo 2 ao veículo e ao carregador; (2) Se o carregador estiver configurado com autenticação RFID, aproxime o cartão ou tag autorizado do leitor; (3) O LED indicador mudará para azul pulsante, confirmando que a carga está em andamento. Em modo de acesso livre (Free Charge), a carga inicia automaticamente ao conectar o cabo, sem necessidade de autenticação.

---

**P7 (pergunta de acompanhamento — testa histórico de conversa):**  
*[Após P6]* **E como eu sei quando o carro terminou de carregar?**

> **Resposta esperada:** O HCA G2 indica o fim da sessão de carga através do **LED indicador**: quando a carga é concluída, o LED muda para **verde fixo**. Além disso, se o sistema estiver integrado a um aplicativo ou portal de gestão via OCPP, você receberá uma notificação digital com o resumo da sessão (energia fornecida, duração e custo, se aplicável).

---

## Estrutura do Repositório

```
goodwe-ev-assistant/
├── README.md                    ← este arquivo
├── Sprint_IA.ipynb              ← notebook principal com o chatbot
├── docs/
│   ├── fluxograma.png           ← fluxograma visual (Miro/Draw.io)
│   └── modelo_de_teste.md       ← perguntas e respostas esperadas
└── .gitignore
```

---

## Como Executar

1. Acesse o notebook `Sprint_IA.ipynb` no Google Colab
2. Configure as chaves de API nos **Secrets do Colab** (🔑):
   - `OPENAI_API_KEY`
   - `LANGSMITH_API_KEY`
3. Execute as células em ordem — os arquivos são baixados automaticamente do Google Drive público
4. Na última célula, o chatbot interativo será iniciado no terminal do Colab

---

## Licença

Projeto acadêmico desenvolvido para o **FIAP EV Challenge 2026** em parceria com a **GoodWe**.  
Uso restrito a fins educacionais.
