# C4 Model Builder — Engenharia de Software II (Turma da Noite)

- **Instituição:** Universidade Estadual da Paraíba (UEPB)
- **Disciplina:** Engenharia de Software II (Turma da Noite)
- **Professora:** Rebeca Barbosa Lourenço
- **Semestre:** 2026.2
- **Aplicação:** [https://uepb-es-projetos.github.io/C4Model-ES2-Noite/](https://uepb-es-projetos.github.io/C4Model-ES2-Noite/)

Ferramenta estática para documentação de arquitetura de software com **C4 Model** (Contexto, Contêineres e Componentes) e geração do relatório em PDF.

## Uso

1. Acesse [https://uepb-es-projetos.github.io/C4Model-ES2-Noite/](https://uepb-es-projetos.github.io/C4Model-ES2-Noite/) e selecione sua equipe.
2. Preencha as etapas (`Identificação`, `Decisões arquiteturais`, `Contexto`, `Contêineres` e `Componentes`).
3. Confira a aba `Revisão` e baixe o documento na aba `Exportação`.
4. Os dados são salvos no `LocalStorage` do navegador; utilize **Exportar JSON / Importar JSON** para backup ou troca de máquina.

## Equipes (6)

### P1 · Conecta Serviços (Equipe E4)
- **Equipe:** Equipe P1
- **Product Owner (PO):** João Gabriel Dos Santos Lima
- **Integrantes:** João Gabriel Dos Santos Lima (PO / Fullstack), Artur Ramalho Cezário (Frontend), Marcelo Alisson (Backend), Gabriel Alves (QA)
- **Descrição:** Aplicativo móvel voltado à conexão entre prestadores autônomos de serviços domésticos e pequenos reparos e contratantes em Patos-PB, com busca por tipo de serviço e bairro.
- **Acesso direto:** [Abrir modelagem C4](https://uepb-es-projetos.github.io/C4Model-ES2-Noite/?equipe=P1)

### P2 · GetFreela (Equipe Getfreela)
- **Equipe:** Equipe P2
- **Product Owner (PO):** José Antônio Ramos da Nóbrega
- **Integrantes:** José Antônio Ramos da Nóbrega (PO / Fullstack), José Vitor Lopes (Backend), Thiago Lustosa Lira (Frontend), Edicarlos Januario Sales (QA)
- **Descrição:** Plataforma para conectar trabalhadores disponíveis para serviços temporários de curta duração (turnos, eventos e substituições) a pequenos estabelecimentos.
- **Acesso direto:** [Abrir modelagem C4](https://uepb-es-projetos.github.io/C4Model-ES2-Noite/?equipe=P2)

### P3 · MapVagas
- **Equipe:** Equipe P3
- **Product Owner (PO):** Vitor Emanuel da Silva Araújo
- **Integrantes:** Vitor Emanuel da Silva Araújo (PO / Fullstack), Delyan Alves Ribeiro (Backend), Gustavo Victor Ferreira Silva (Frontend), Murilo Vital de Oliveira (QA)
- **Descrição:** Plataforma web que exibe vagas de emprego locais de Patos-PB em um mapa interativo e organiza o acompanhamento das candidaturas.
- **Acesso direto:** [Abrir modelagem C4](https://uepb-es-projetos.github.io/C4Model-ES2-Noite/?equipe=P3)

### P4 · UEPB Connect
- **Equipe:** Equipe P4
- **Product Owner (PO):** Murilo Xavier
- **Integrantes:** Murilo Xavier (PO), Italo Dias, Kaua Dalysson, Laryssa Medeiros, Nixon Alves
- **Descrição:** Plataforma para centralização de oportunidades acadêmicas e profissionais (estágios, bolsas, projetos e eventos) para estudantes e coordenadores da UEPB.
- **Acesso direto:** [Abrir modelagem C4](https://uepb-es-projetos.github.io/C4Model-ES2-Noite/?equipe=P4)

### P5 · Orama
- **Equipe:** Equipe P5
- **Product Owner (PO):** Natan Alencar Maia
- **Integrantes:** Natan Alencar Maia (PO), Thiago Monteiro de Sousa (Tech Lead), Thiago Ramalho da Silva (Requisitos/UX), Lucas Lima Dantas (Qualidade/Doc)
- **Descrição:** Plataforma web de automatização na busca e aplicação de vagas em TI, com análise de compatibilidade currículo x vaga (ATS + IA) e acompanhamento de candidaturas.
- **Acesso direto:** [Abrir modelagem C4](https://uepb-es-projetos.github.io/C4Model-ES2-Noite/?equipe=P5)

### P6 · Monitoramento de Vagas (Super Poderosas)
- **Equipe:** Equipe P6
- **Product Owner (PO):** Gabriel Arcanjo Guimarães Bezerra Nascimento
- **Integrantes:** Gabriel Arcanjo Guimarães Bezerra Nascimento (PO / Fullstack), Cleberson de Medeiros França (UX / Qualidade / Fullstack), Pedro Ferreira Letão Filho (Requisitos / Frontend), Artur Santos Carneiro (Modelagem / QA)
- **Descrição:** Sistema agregador e de monitoramento periódico de vagas de emprego de múltiplas fontes externas, com notificações automáticas e modelo freemium.
- **Acesso direto:** [Abrir modelagem C4](https://uepb-es-projetos.github.io/C4Model-ES2-Noite/?equipe=P6)

## Execução local

```bash
python -m http.server 8000
```
