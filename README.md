# 🗺️ Project Knowledge Map

<p align="center">
  <img src="assets/hero.svg" width="100%" alt="Um mapa pequeno. Nunca mais perdido no código. Project Knowledge Map: arquitetura do projeto em markdown, pronta pra qualquer agente de código.">
</p>

<p align="center">
  <img alt="Licença MIT" src="https://img.shields.io/badge/licen%C3%A7a-MIT-0f766e">
  <img alt="Formato" src="https://img.shields.io/badge/formato-markdown%20puro-1e293b">
  <img alt="Plataformas" src="https://img.shields.io/badge/plataformas-5-b45309">
  <img alt="Mantido por" src="https://img.shields.io/badge/mantido%20por-AJS%20%C2%B7%20ALJS%202026-475569">
  <a href="https://github.com/andrejeller"><img alt="GitHub" src="https://img.shields.io/badge/github-%40andrejeller-1e293b?logo=github"></a>
</p>

Seu agente recebe uma tarefa pequena. Para cumprir, ele lê o projeto quase inteiro — gasta contexto, perde o fio da meada, e às vezes inventa uma dependência que não existe.

**Project Knowledge Map** é o antídoto: um mapa pequeno e sempre atualizado da arquitetura do seu projeto, guardado dentro do próprio repositório, para o agente nunca mais precisar reler tudo só para saber onde fica o quê.

> 💡 **Por que "mapa"?** Um mapa não é o território — é um resumo que te ajuda a não se perder nele. É exatamente isso que `.ai/map.md` faz pelo seu agente.

---

## 🗺️ Neste mapa

- [O problema que ela resolve](#o-problema-que-ela-resolve)
- [Como funciona](#como-funciona)
- [O que ela gera no seu projeto](#o-que-ela-gera-no-seu-projeto)
- [Funciona com qualquer linguagem ou stack](#funciona-com-qualquer-linguagem-ou-stack)
- [Instalação por plataforma](#instalação-por-plataforma)
- [Como usar no dia a dia](#como-usar-no-dia-a-dia)
- [Exemplo completo](#exemplo-completo)
- [Regras que a skill segue](#regras-que-a-skill-segue)
- [Perguntas frequentes](#perguntas-frequentes)
- [Contribuindo](#contribuindo)
- [Licença](#licença)

---

## O problema que ela resolve

Agentes de IA que trabalham em projetos grandes caem sempre na mesma armadilha: para fazer uma mudança pequena, acabam lendo arquivos inteiros, módulos distantes, às vezes o repositório inteiro, só para entender "quem depende de quem". O preço é alto — contexto gasto com código que não será tocado, partes do sistema que saem de vista, e o risco real de o agente inventar uma dependência que não existe.

O **Project Knowledge Map** resolve isso com um índice pequeno — `.ai/map.md` e `.ai/modules/*.md` — que o agente consulta antes de abrir qualquer código. É **markdown puro**: sem build, sem dependência, sem ferramenta específica.

<table>
<tr>
<td width="460" valign="top">

<img src="assets/sem-mapa-vs-com-mapa.svg" width="440" alt="Comparação entre o caminho sem mapa e o caminho com Project Knowledge Map">

</td>
<td valign="top">

**Sem mapa**, o agente:
- lê o repositório quase inteiro para uma mudança pequena
- gasta contexto com código que nem vai tocar
- corre o risco de alucinar uma dependência que não existe

**Com o mapa**, o mesmo agente:
- lê só `.ai/map.md` — um índice pequeno
- abre apenas o módulo e os arquivos certos
- edita com o contexto certo, sem reler o resto

</td>
</tr>
</table>

## Como funciona

A skill define três fluxos, acionados em momentos diferentes do trabalho do agente — e eles formam um ciclo: terminar a manutenção de uma tarefa é o que deixa o mapa pronto para a consulta da próxima.

<table>
<tr>
<td width="460" valign="top">

<img src="assets/ciclo-setup-consulta-manutencao.svg" width="440" alt="Ciclo dos três fluxos: Setup, Consulta e Manutenção">

</td>
<td valign="top">

**Setup** · uma vez, quando ainda não existe `.ai/map.md` — varre os módulos e documenta cada um a partir do código real, nunca por suposição.

**Consulta** · antes de editar qualquer módulo mapeado — lê `map.md`, localiza o módulo da tarefa, abre só o arquivo que vai editar.

**Manutenção** · depois de qualquer mudança relevante — atualiza o módulo afetado e, se preciso, a tabela de dependências. Faz parte da definição de "tarefa concluída", como rodar os testes.

</td>
</tr>
</table>

Em formato de fluxograma, o mesmo ciclo — agora com a ramificação para quando a tarefa cria um módulo novo:

<p align="center">
  <img src="assets/fluxograma-completo.svg" width="920" alt="Fluxograma completo do ciclo, incluindo a ramificação de módulo novo">
</p>

## O que ela gera no seu projeto

```
seu-projeto/
├── .ai/
│   ├── map.md                 ← índice geral: 1 parágrafo por módulo + tabela de dependências
│   └── modules/
│       ├── auth.md            ← 1 arquivo por módulo mapeado
│       ├── billing.md
│       └── api.md
└── src/
    └── ... (seu código normal, intocado)
```

<table>
<tr>
<td width="460" valign="top">

<img src="assets/anatomia-arquivo-modulo.svg" width="440" alt="Anatomia de um arquivo .ai/modules/<nome>.md">

</td>
<td valign="top">

Cada `.ai/modules/<nome>.md` segue sempre a mesma forma:

- **Propósito** — 2-3 frases do que o módulo faz
- **Arquivos principais** — caminhos reais, nunca inventados
- **Interface pública** — o que outros módulos chamam
- **Dependências** — internas (módulos) e externas (bibliotecas)
- **Armadilhas conhecidas** — "não mexa aqui sem checar X"
- **Atualizado em / commit** — sinal de que o resumo pode estar velho

</td>
</tr>
</table>

Veja um exemplo completo e realista em [`examples/exemplo-saas/.ai/`](examples/exemplo-saas/.ai/).

## Funciona com qualquer linguagem ou stack

Essa skill **não foi feita só para PHP, nem para nenhuma linguagem específica**. Ela serve para qualquer projeto de código — backend, frontend, mobile, monorepo, biblioteca — porque o que ela produz é texto markdown puro, e o critério para "interface pública" se adapta ao que existir no código (`export`, `def `, `public function`, `func `...). O mesmo vale para quem a usa: qualquer agente capaz de ler e escrever arquivos no repositório pode seguir essas instruções, não só Claude Code.

## Instalação por plataforma

O conteúdo é texto markdown puro — nenhuma sintaxe de ferramenta específica. A pasta [`platforms/`](platforms/) traz esse mesmo conteúdo já no formato e no caminho que cada ferramenta espera; basta copiar a pasta certa para dentro do seu projeto.

<table>
<tr>
<td width="460" valign="top">

<img src="assets/mapa-plataformas.svg" width="440" alt="Uma fonte, instalada em cinco plataformas diferentes">

</td>
<td valign="top">

- **Claude Code** — plugin, ou `SKILL.md` copiado
- **Cursor** — `.cursor/rules/project-knowledge-map.mdc`
- **Windsurf** — `.windsurf/rules/project-knowledge-map.md`
- **GitHub Copilot** — `.github/copilot-instructions.md`
- **Qualquer outro agente** — `AGENTS.md` na raiz

</td>
</tr>
</table>

| Plataforma | O que copiar | Onde fica no seu projeto |
|---|---|---|
| **Claude Code** (plugin) | instalar via marketplace (veja abaixo) | gerenciado pelo Claude Code |
| **Claude Code** (manual) | [`skills/project-knowledge-map/SKILL.md`](skills/project-knowledge-map/SKILL.md) | `.claude/skills/project-knowledge-map/SKILL.md` |
| **Cursor** | [`platforms/cursor/.cursor/`](platforms/cursor/.cursor/) | `.cursor/rules/project-knowledge-map.mdc` |
| **Windsurf** | [`platforms/windsurf/.windsurf/`](platforms/windsurf/.windsurf/) | `.windsurf/rules/project-knowledge-map.md` |
| **GitHub Copilot** | [`platforms/github-copilot/.github/`](platforms/github-copilot/.github/) | `.github/copilot-instructions.md` |
| **Qualquer outro agente** (Codex CLI, Amp, Zed, Jules, etc.) | [`platforms/generic/AGENTS.md`](platforms/generic/AGENTS.md) | `AGENTS.md` na raiz do projeto |

### Claude Code — como plugin (recomendado)

```bash
# dentro do Claude Code
/plugin marketplace add <url-deste-repositorio>
/plugin install project-knowledge-map
```

### Claude Code — cópia manual

```bash
mkdir -p .claude/skills/project-knowledge-map
curl -o .claude/skills/project-knowledge-map/SKILL.md \
  https://raw.githubusercontent.com/<usuario>/<repositorio>/main/skills/project-knowledge-map/SKILL.md
```

### Cursor

Copie a pasta `.cursor/` de [`platforms/cursor/.cursor/`](platforms/cursor/.cursor/) para a raiz do seu projeto (ou só o arquivo `.cursor/rules/project-knowledge-map.mdc`, se já tiver outras regras lá).

### Windsurf

Copie a pasta `.windsurf/` de [`platforms/windsurf/.windsurf/`](platforms/windsurf/.windsurf/) para a raiz do seu projeto (ou só o arquivo `.windsurf/rules/project-knowledge-map.md`).

### GitHub Copilot

Copie o arquivo de [`platforms/github-copilot/.github/copilot-instructions.md`](platforms/github-copilot/.github/copilot-instructions.md) para `.github/copilot-instructions.md` no seu projeto. Se já existir um arquivo lá, cole o conteúdo dentro dele em vez de sobrescrever.

### Qualquer outro agente (via AGENTS.md)

[`AGENTS.md`](platforms/generic/AGENTS.md) é uma convenção aberta, lida por vários agentes de código (Codex CLI, Amp, Zed, Jules e outros) quando colocada na raiz do repositório. Copie [`platforms/generic/AGENTS.md`](platforms/generic/AGENTS.md) para a raiz do seu projeto — ou, se já tiver um `AGENTS.md`, cole essa seção dentro dele.

Para um agente que não suporte nenhuma dessas convenções, basta colar o conteúdo de `skills/project-knowledge-map/SKILL.md` (sem o cabeçalho YAML do topo) como instrução de sistema.

> **Mantendo os adaptadores em sincronia**: o conteúdo-fonte é [`skills/project-knowledge-map/SKILL.md`](skills/project-knowledge-map/SKILL.md). Os arquivos em `platforms/` são cópias adaptadas para o formato de cada ferramenta — se você alterar as instruções, atualize o arquivo-fonte e replique a mudança nos adaptadores.

## Como usar no dia a dia

Alguns exemplos de como pedir para o agente acionar a skill:

- *"Esse projeto ainda não tem `.ai/map.md`. Rode o setup do mapa de conhecimento antes de começar."*
- *"Antes de editar o módulo de pagamentos, consulte o mapa de conhecimento do projeto."*
- *"Terminei a tarefa — atualize o mapa de conhecimento se algo relevante mudou."*

Na prática, depois que `.ai/map.md` existe, o próprio agente deve **consultar o mapa por conta própria antes de editar** e **atualizá-lo depois de editar**, como parte do seu fluxo normal de trabalho — sem que você precise pedir a cada tarefa.

## Exemplo completo

A pasta [`examples/exemplo-saas/`](examples/exemplo-saas/) contém um mapa fictício de um SaaS simples (módulos `auth`, `billing`, `db`, `api`, `notifications`), gerado seguindo exatamente o formato que a skill produz. Use como referência do nível de detalhe esperado — nem um resumo vago demais, nem uma cópia do código.

## Regras que a skill segue

- Nunca lê o código inteiro do projeto de uma vez; segue sempre `.ai/map.md` → módulo específico → arquivo específico.
- Nunca escreve no mapa algo que não foi verificado no código real — sem inferências não checadas (quando não há certeza, escreve "a confirmar").
- Mantém cada arquivo de módulo curto (idealmente abaixo de 100 linhas); se crescer demais, é sinal de que o módulo deveria ser dividido em dois.
- Não usa sintaxe específica de nenhuma ferramenta no mapa — ele precisa ser lido por qualquer agente de código, não só por um.

## Perguntas frequentes

**Isso substitui a documentação do projeto?**
Não. É um índice voltado para agentes de IA navegarem o código com eficiência, não documentação para humanos (embora nada impeça humanos de lerem também).

**Preciso instalar alguma dependência?**
Não. É apenas markdown dentro do próprio repositório.

**Funciona em monorepos?**
Sim — trate cada pacote/app do monorepo como um "diretório de primeiro nível" na etapa de Setup, ou peça ao agente para gerar um `.ai/map.md` por pacote, conforme o tamanho do monorepo.

**O mapa pode ficar desatualizado?**
Pode, se o fluxo de Manutenção for ignorado. Por isso a linha `Atualizado em: <data> (commit: <hash>)` existe: ela dá ao agente um jeito de perceber que um resumo pode estar velho e reconferir no código antes de confiar nele.

## Contribuindo

Sugestões, correções e melhorias na skill são bem-vindas via issues ou pull requests. A forma mais simples de propor uma mudança é editar `skills/project-knowledge-map/SKILL.md` diretamente (o conteúdo-fonte) e explicar o motivo da mudança na descrição do PR. Se a mudança for relevante para todos os agentes, replique-a também nos adaptadores em `platforms/`.

## Licença

Distribuído sob a licença MIT — veja [LICENSE](LICENSE).

---

<p align="center">
  <sub>O mapa termina aqui — o território é o seu código.</sub><br/>
  <sub>Project Knowledge Map · criado por <b>AJS</b> · <b>ALJS 2026</b> · <a href="https://github.com/andrejeller">@andrejeller</a></sub>
</p>
