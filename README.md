<div align="center">

<img src="gen-pulse-logo.png" width="320" alt="GenPulse">

# GenPulse

### Preparação para a OAB orientada por dados e IA

**Washington Campos** · Fundador, produto e engenharia<br>
**Estado** · 1ª fase em produção. 2ª fase em desenvolvimento.

![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-Front%20e%20API-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Dados-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![GenAI](https://img.shields.io/badge/GenAI-Tutoria%20contextual-8E75B2?style=for-the-badge)

[Site oficial](https://genpulse.com.br) · [Área do estudante](https://estudante.genpulse.com.br/login) · [English](README.en.md)

</div>

## Em uma frase

O **GenPulse** ajuda candidatos à OAB a transformar o desempenho em questões, treinos e simulados em decisões de estudo. A plataforma reúne questões de provas oficiais, diagnóstico, trilhas adaptativas e a **GenAI**, uma assistente que usa o contexto da atividade do estudante para orientar revisões e práticas.

## Minha atuação

Sou **Washington Campos, fundador do GenPulse**. Trabalho na concepção do produto, no design das jornadas e na engenharia full stack, da experiência de estudo em React aos serviços de conteúdo, acompanhamento e IA. Minha atuação inclui definir que evidências sustentam uma recomendação, organizar a evolução do banco de questões e estabelecer limites para tutoria, privacidade e governança do conteúdo.

## Por que o GenPulse?

Depois de um simulado, a nota indica o resultado. Para decidir o que estudar a seguir, também importa entender **onde os erros se repetem, como o tempo foi gasto e o que falta revisar**. O GenPulse organiza esses sinais por disciplina, assunto e tentativa. Quanto menor a amostra, mais cautelosa deve ser a leitura do desempenho.

## Principais recursos

| Recurso | O que entrega | Situação |
|---|---|---|
| **Diagnóstico e trilha semanal** | Avaliação inicial e sugestões de missões de treino e revisão conforme o histórico. | ✅ 1ª fase |
| **Banco de questões e simulados** | Questões de provas oficiais, treino livre ou cronometrado, simulados de edições anteriores e simulados gerados com base na matriz do exame. | ✅ 1ª fase |
| **Desempenho e revisão** | Acurácia, ritmo e histórico por disciplina e período, revisão de erros e registro de confiança na resposta. | ✅ 1ª fase |
| **GenAI e GenCoach** | Tutoria para praticar questões e revisar explicações. O GenCoach usa resultados e atividade recente para orientar próximos passos. | ✅ 1ª fase |
| **Legislação e resumos** | Consulta ao Vade Mecum, leitura de resumos e materiais salvos para revisão. | ✅ 1ª fase |
| **Governança e psicometria** | Revisão de conteúdo e gabaritos, auditoria periódica das questões e conferência humana com a fonte oficial. | ✅ Operação interna |
| **Preparação para a 2ª fase** | Jornada voltada a peças, questões discursivas e fundamentação jurídica. | 🛠️ Em desenvolvimento. O cadastro atual abre a 1ª fase |

### Produto em imagens

![Área de Legislação e Resumos do GenPulse, com navegação do Vade Mecum e leitura de um artigo](capturas/legislacao-e-resumos.webp)

Tela de Legislação e Resumos apresentada no site oficial.

## Arquitetura

A interface React organiza a experiência por recurso e usa ViewModels em seus fluxos de estudo. A API Node.js/Express atende a área do estudante e a administração, e conecta os módulos de questões, tentativas, adaptação e GenAI ao PostgreSQL.

```text
┌────────────────────────────────────────────────────────┐
│                 Camada de apresentação                 │
│        React · Área do estudante · Administração       │
├────────────────────────────────────────────────────────┤
│                  Camada de aplicação                   │
│         API Express · Trilhas · GenAI e GenCoach       │
├────────────────────────────────────────────────────────┤
│             Camada de dados e integrações              │
│        PostgreSQL · Repositórios · Fontes jurídicas     │
├────────────────────────────────────────────────────────┤
│                   Camada de domínio                    │
│         Questões · Tentativas · Evidências de uso      │
└────────────────────────────────────────────────────────┘
```

As tentativas preservam o contexto da questão apresentada. A atualização do banco passa por revisão de conteúdo, inclusive nos casos de correção de gabarito. O histórico dá suporte a revisões e comparações entre sessões.

## Inteligência comportamental e IA aplicada

- **Telemetria de estudo.** A plataforma usa sinais como acertos, tempo de resposta, questões em branco, revisões e histórico de tentativas para contextualizar o desempenho e orientar a trilha.
- **GenAI.** A assistência combina recuperação de conteúdo jurídico e pedagógico com o contexto pertinente da sessão ou do progresso. O modo tutor conduz exercícios e explicações. O **GenCoach** transforma evidências recentes em orientação de estudo.
- **Qualidade do banco.** A auditoria psicométrica utiliza indicadores da Teoria Clássica dos Testes, como proporção de acertos e comportamento das alternativas. Resultados suspeitos viram candidatos para conferência humana com a prova oficial. A auditoria opera em leitura e fica separada do cálculo das notas dos estudantes.

## Como funciona no dia a dia

```text
Diagnóstico → Treino ou simulado → Leitura do desempenho → Revisão e próxima missão
```

1. Faça o diagnóstico para estabelecer um ponto de partida.
2. Pratique por assunto, faça um treino com tempo ou simule uma edição da prova.
3. Confira os resultados, o ritmo e os temas que merecem atenção.
4. Revise as questões, consulte a legislação ou peça ajuda à GenAI.
5. Use a trilha semanal para escolher o próximo exercício.

## Tecnologias e operação

| Área | Tecnologias |
|---|---|
| Aplicação web | React, Vite, TypeScript e Tailwind CSS |
| Serviços e dados | Node.js, Express e PostgreSQL |
| IA aplicada | Recuperação de contexto, tutoria conversacional e orientação a partir de evidências de estudo |
| Operação | Docker e GitHub Actions para verificações e publicação |

A plataforma tem sessões autenticadas, papéis separados para estudantes e administração e registro do aceite de termos. Os resultados e o histórico de estudo seguem o escopo da conta. A assistência por IA usa controles próprios de acesso e escopo, além de mecanismos para limitar o conteúdo recuperado ao contexto educacional.

## Próximas etapas

- Ampliar a cobertura das explicações de questões e suas referências de estudo.
- Continuar calibrando a recomendação de trilhas e os indicadores de qualidade do banco com evidências de uso.
- Evoluir a experiência de preparação para peças e discursivas da 2ª fase.

## Sobre este repositório

Este repositório público apresenta o produto, sua arquitetura e as decisões de engenharia. A implementação fica em um repositório privado.

*Panorama atualizado em 11 de dezembro de 2026.*
