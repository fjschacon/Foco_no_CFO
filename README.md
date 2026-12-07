<div align="center">

<img src="assets/logo.png" alt="Logo do Foco no CFO" width="120" />

# Foco no CFO

**Plataforma de estudos com IA e gamificação para o concurso de Oficial da Polícia Militar de São Paulo (CFO, Academia do Barro Branco).**

[![Site em produção](https://img.shields.io/badge/em%20produção-foconocfo.com.br-d4a017?style=for-the-badge)](https://foconocfo.com.br)

![React](https://img.shields.io/badge/React_18-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-0F172A?style=flat-square&logo=tailwindcss&logoColor=38BDF8)
![Supabase](https://img.shields.io/badge/Supabase-1C1C1C?style=flat-square&logo=supabase&logoColor=3ECF8E)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Deno](https://img.shields.io/badge/Edge_Functions_(Deno)-000000?style=flat-square&logo=deno&logoColor=white)
![Google Gemini](https://img.shields.io/badge/Google_Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)

</div>

<div align="center">
  <img src="assets/demo-comercial.gif" alt="Prévia em vídeo da plataforma Foco no CFO no celular" width="270" />
  <br/><sub>Prévia do vídeo de apresentação (<a href="assets/videos/00-comercial.mp4">assista completo com som</a>)</sub>
</div>


## O que é

O Foco no CFO é uma plataforma completa de preparação para um dos concursos mais concorridos de São Paulo. Eu idealizei, desenvolvi e mantenho o produto inteiro sozinho: do banco de dados à interface, da integração com IA ao conteúdo das aulas.

A ideia central é simples: **estudar o que cai na prova**. A plataforma cruza o edital com as provas anteriores e organiza o estudo em aulas curtas, questões reais, simulados e revisão espaçada, com IA ajudando o aluno em cada etapa.

| | |
| --- | --- |
| **166 aulas** em 13 matérias do edital | **683 questões reais** de provas anteriores, ligadas às aulas |
| **Plano de estudos** com 341 aulas mapeadas | **Em produção**, com alunos ativos |

## Principais funcionalidades

- 📚 **Aulas que contam histórias.** Cada aula é narrada como um stand-up de cursinho, com personagens, humor e linguagem do dia a dia. Os blocos que já caíram na prova ganham o destaque "🎯 Já caiu na prova", com o ano e a pegadinha da banca; o que quase nunca cai vem resumido.
- 🧩 **Blocos interativos dentro da teoria.** Linhas do tempo, passo a passo, abas, mapas mentais, mini-checagens e animações de Física em que o aluno muda os valores e vê o movimento.
- 🔊 **Áudio da aula** gerado por IA, dividido por bloco e por parágrafo para o aluno pular direto ao trecho que quer ouvir.
- 🤖 **Mentor IA.** Um professor virtual que tira dúvidas a qualquer hora, dentro do contexto da aula.
- ✍️ **Correção de redação por IA**, no padrão da prova, com nota e comentários.
- 📝 **Simulados e provas oficiais** com caderno no estilo da prova, cronômetro, salvamento automático, ranking da turma e relatório de dificuldades por matéria.
- 🃏 **Flashcards** com revisão espaçada.
- 🏃 **Treino do TAF** (teste físico) com rotina semanal e plano alimentar sugerido por IA.
- 🎖️ **Gamificação militar.** Patentes, conquistas com raridade (comum, rara, épica, lendária), sequências de estudo e celebrações animadas.
- 🛠️ **Área administrativa completa**, com estúdio de conteúdo com IA, banco de questões, provas oficiais e gestão do negócio ([detalhes abaixo](#área-administrativa)).
- 💳 **Pagamentos integrados**, com plano e permissões decididos sempre no servidor.

## Área administrativa

Por trás da área do aluno há um painel completo para quem produz o conteúdo e administra a plataforma. Tudo protegido por regras no próprio banco de dados: só a conta de admin enxerga estas telas.

- **Gerador e Editor de Aulas.** Gera a aula com IA a partir do plano de estudos do edital e abre um editor em abas: dados gerais e vídeo do YouTube, teoria, questões e flashcards. Na teoria, um chat com a IA altera só o trecho pedido (aprofundar um bloco, inserir imagem, gráfico ou exemplo) e mostra a prévia exatamente como o aluno vai ver. Cada aula guarda o histórico de versões, e há reescrita em lote das aulas no tom de cursinho.
- **Feedback dos alunos dentro do estúdio.** Nota média por aula, motivos das notas baixas e erros reportados pelos alunos, com aviso de novidades no sininho.
- **Banco de Questões.** Importação de provas antigas em PDF, com as questões extraídas por IA; criação de questões inéditas com IA, focadas no edital; vínculo das questões às aulas; material de apoio para os simulados. O banco do CFO tem mais de 2.200 questões.
- **Fontes da IA (RAG).** Lista auditável de sites confiáveis que a IA pode consultar.
- **Provas oficiais.** Criação da prova com data, duração e sala de espera, sorteio das questões, tema da redação gerado por IA, correção das redações em fila e divulgação do ranking.
- **Banco de concursos.** A plataforma atende mais de um concurso: cada edital tem matérias, TAF, redação e data prevista da prova.
- **Painel de desempenho do curso.** Termômetro geral da turma, frequência, fixação e o que melhorar.
- **Gestão do negócio.** Planos, preços, cupons, alunos, relatos de bugs e cotas de uso da IA.

<table>
<tr><td width="50%" align="center"><img src="assets/admin/01-gerador-de-aulas.jpg" alt="Gerador e Editor de Aulas" /><br/><sub>Gerador e Editor de Aulas</sub></td><td width="50%" align="center"><img src="assets/admin/02-aulas-por-materia.jpg" alt="Aulas por matéria, com nota dos alunos" /><br/><sub>Aulas por matéria, com nota dos alunos</sub></td></tr>
<tr><td width="50%" align="center"><img src="assets/admin/03-editor-teoria-com-ia.jpg" alt="Editor da teoria com chat de IA" /><br/><sub>Editor da teoria com chat de IA</sub></td><td width="50%" align="center"><img src="assets/admin/04-editor-questoes.jpg" alt="Questões vinculadas à aula" /><br/><sub>Questões vinculadas à aula</sub></td></tr>
<tr><td width="50%" align="center"><img src="assets/admin/05-gestao-academica.jpg" alt="Gestão acadêmica do concurso" /><br/><sub>Gestão acadêmica do concurso</sub></td><td width="50%" align="center"><img src="assets/admin/06-nova-prova-oficial.jpg" alt="Criação de prova oficial" /><br/><sub>Criação de prova oficial</sub></td></tr>
<tr><td width="50%" align="center"><img src="assets/admin/07-banco-de-concursos.jpg" alt="Banco de concursos e editais" /><br/><sub>Banco de concursos e editais</sub></td></tr>
</table>

## Destaques técnicos

- **IA só no servidor.** As chamadas ao Google Gemini passam por Edge Functions do Supabase. As chaves nunca chegam ao navegador, e um rodízio de chaves e modelos mantém o serviço de pé quando uma cota acaba.
- **Segurança no banco.** Regras de acesso por linha (Row Level Security) no PostgreSQL: cada aluno lê e grava só o que é dele, e as áreas de admin são protegidas no próprio banco. Há uma bateria de testes de segurança automatizada.
- **Pipeline de conteúdo com IA e revisão humana.** As aulas são geradas, revisadas por checklist e catalogadas para não repetir assunto, questão, flashcard ou imagem entre aulas. Cada aula tem histórico de versões.
- **Mobile first.** Todas as telas funcionam de 360 px de largura ao computador, nos modos claro e escuro, com áreas de toque de pelo menos 44 px.
- **Provas oficiais em tempo real.** Sala de espera, relógio do servidor, correção de redações em fila e divulgação de ranking.
- **Deploy contínuo** na Vercel a partir do GitHub, com fluxo de Pull Request.

## Arquitetura

```mermaid
flowchart LR
    A[Aluno no navegador<br/>React + Vite + Tailwind] -->|login e dados| B[(Supabase<br/>PostgreSQL + RLS)]
    A -->|pedidos de IA| C[Edge Functions<br/>Deno]
    C -->|chaves só no servidor| D[Google Gemini]
    C --> B
    E[Gateway de pagamento] -->|webhook| C
    F[Vercel] -->|publica o site| A
```

## Galeria

### Telas (computador)

<table>
<tr><td width="50%" align="center"><img src="assets/telas/01-pagina-inicial.jpg" alt="Página inicial" /><br/><sub>Página inicial</sub></td><td width="50%" align="center"><img src="assets/telas/02-funcionalidades.jpg" alt="Funcionalidades" /><br/><sub>Funcionalidades</sub></td></tr>
<tr><td width="50%" align="center"><img src="assets/telas/03-boas-vindas.jpg" alt="Boas-vindas com tour guiado" /><br/><sub>Boas-vindas com tour guiado</sub></td><td width="50%" align="center"><img src="assets/telas/04-carreira-militar.jpg" alt="Carreira Militar (gamificação)" /><br/><sub>Carreira Militar (gamificação)</sub></td></tr>
<tr><td width="50%" align="center"><img src="assets/telas/05-base-de-estudos.jpg" alt="Base de Estudos por matéria" /><br/><sub>Base de Estudos por matéria</sub></td><td width="50%" align="center"><img src="assets/telas/06-aula-abertura.jpg" alt="Aula: abertura e papo reto sobre a prova" /><br/><sub>Aula: abertura e papo reto sobre a prova</sub></td></tr>
<tr><td width="50%" align="center"><img src="assets/telas/07-aula-ja-caiu-na-prova.jpg" alt="Aula: "Já caiu na prova" e a história" /><br/><sub>Aula: "Já caiu na prova" e a história</sub></td></tr>
</table>

### Vídeos curtos (celular)

Série de vídeos verticais que produzi para divulgar a plataforma, um por funcionalidade. Clique para assistir.

<table>
<tr><td align="center"><a href="assets/videos/00-comercial.mp4"><img src="assets/stories/00-comercial.jpg" alt="Vídeo: Comercial" width="160" /></a><br/><sub>▶ Comercial</sub></td><td align="center"><a href="assets/videos/01-redacao-ia.mp4"><img src="assets/stories/01-redacao-ia.jpg" alt="Vídeo: Redação IA" width="160" /></a><br/><sub>▶ Redação IA</sub></td><td align="center"><a href="assets/videos/02-raio-x-da-prova.mp4"><img src="assets/stories/02-raio-x-da-prova.jpg" alt="Vídeo: Raio-X da Prova" width="160" /></a><br/><sub>▶ Raio-X da Prova</sub></td><td align="center"><a href="assets/videos/03-questoes-livres.mp4"><img src="assets/stories/03-questoes-livres.jpg" alt="Vídeo: Questões Livres" width="160" /></a><br/><sub>▶ Questões Livres</sub></td></tr>
<tr><td align="center"><a href="assets/videos/04-flashcards.mp4"><img src="assets/stories/04-flashcards.jpg" alt="Vídeo: Flashcards" width="160" /></a><br/><sub>▶ Flashcards</sub></td><td align="center"><a href="assets/videos/05-treino-taf.mp4"><img src="assets/stories/05-treino-taf.jpg" alt="Vídeo: Treino TAF" width="160" /></a><br/><sub>▶ Treino TAF</sub></td><td align="center"><a href="assets/videos/06-simulados.mp4"><img src="assets/stories/06-simulados.jpg" alt="Vídeo: Simulados" width="160" /></a><br/><sub>▶ Simulados</sub></td><td align="center"><a href="assets/videos/07-estatisticas.mp4"><img src="assets/stories/07-estatisticas.jpg" alt="Vídeo: Estatísticas" width="160" /></a><br/><sub>▶ Estatísticas</sub></td></tr>
<tr><td align="center"><a href="assets/videos/08-mentor-ia.mp4"><img src="assets/stories/08-mentor-ia.jpg" alt="Vídeo: Mentor IA" width="160" /></a><br/><sub>▶ Mentor IA</sub></td><td align="center"><a href="assets/videos/09-material-de-apoio.mp4"><img src="assets/stories/09-material-de-apoio.jpg" alt="Vídeo: Material de Apoio" width="160" /></a><br/><sub>▶ Material de Apoio</sub></td><td align="center"><a href="assets/videos/10-carreira-militar.mp4"><img src="assets/stories/10-carreira-militar.jpg" alt="Vídeo: Carreira Militar" width="160" /></a><br/><sub>▶ Carreira Militar</sub></td></tr>
</table>


## Meu papel

Projeto 100% autoral. Fiz o produto de ponta a ponta:

- **Produto e UX:** pesquisa com o público, fluxo de estudo, gamificação e design das telas.
- **Front-end:** React, rotas, componentes reutilizáveis, tema claro e escuro, responsividade.
- **Back-end:** modelagem do banco, regras de segurança (RLS), funções no servidor, webhooks de pagamento.
- **IA aplicada:** engenharia de prompt, geração e revisão de conteúdo, áudio, correção de redação, mentor virtual.
- **Operação:** deploy, monitoramento, suporte aos alunos e evolução guiada pelas avaliações das aulas.

> O código-fonte é privado, porque o produto está em produção. Este repositório apresenta o projeto. Fico à vontade para mostrar o código e a arquitetura em uma conversa técnica.

## English summary

**Foco no CFO** is a production study platform for the São Paulo Military Police officer exam. I built and run it solo: React + Vite + Tailwind on the front end, Supabase (PostgreSQL with Row Level Security, Edge Functions) on the back end, and Google Gemini for AI features such as story-driven lessons, an AI tutor, essay grading and lesson audio. It includes gamification, timed mock exams with live rankings, spaced-repetition flashcards, an admin content studio and integrated payments. Source code is private; happy to walk through it in a technical interview.

## Contato

[![GitHub](https://img.shields.io/badge/GitHub-fjschacon-181717?style=flat-square&logo=github)](https://github.com/fjschacon)
[![Site](https://img.shields.io/badge/Site-foconocfo.com.br-d4a017?style=flat-square)](https://foconocfo.com.br)
