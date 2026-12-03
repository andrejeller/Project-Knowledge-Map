<!-- Adaptado de skills/project-knowledge-map/SKILL.md deste repositório. Mantenha sincronizado manualmente se o original mudar.
     AGENTS.md é uma convenção aberta lida por diversos agentes de código (ex.: Codex CLI, Amp, Zed, Jules, e outros)
     quando colocado na raiz do repositório. Se o seu projeto já tem um AGENTS.md, cole esta seção dentro dele
     em vez de substituir o arquivo.
     project-knowledge-map · criado por andrejeller (AJS) · ALJS 2026 -->

# Mapa de conhecimento do projeto

O objetivo é dar ao agente um índice pequeno e sempre atualizado da arquitetura do projeto, para que ele não precise reler o código inteiro nem "perder de vista" as partes que não está tocando agora. O manual é markdown puro — funciona igual em qualquer agente que leia arquivos do repositório.

## Quando usar cada fluxo

- **Setup**: o repositório ainda não tem `.ai/map.md`.
- **Consulta**: antes de tocar em qualquer módulo já mapeado.
- **Manutenção**: depois de qualquer tarefa que mude interface pública, dependências ou comportamento notável de um módulo mapeado.

## Setup (primeira vez num projeto)

1. Liste os diretórios de primeiro nível dentro do código-fonte, ignorando `node_modules`, `vendor`, `build`, `.git` e pastas geradas.
2. Para cada diretório/domínio, identifique a partir do código real (nunca invente):
   - propósito (2-3 frases)
   - arquivos principais
   - interface pública (funções, classes, endpoints exportados — procure por `export`, `def `, `public function`, `func `, conforme a linguagem)
   - dependências internas (o que importa de outros módulos) e externas (bibliotecas)
3. Crie `.ai/map.md`: um parágrafo por módulo (o que faz, arquivos-chave, quem depende de quem, e uma nota "não mexa aqui sem checar X" quando houver uma restrição real), seguido de uma tabela de dependências (módulo → depende de → módulo).
4. Crie um `.ai/modules/<nome>.md` por módulo, com: propósito, interface pública, dependências internas/externas, armadilhas conhecidas, e a linha `Atualizado em: <data ISO> (commit: <hash curto>)`.
5. Onde não houver certeza, escreva "a confirmar" em vez de adivinhar uma dependência ou comportamento.

## Consulta (antes de editar código)

1. Leia só `.ai/map.md` primeiro — nunca o código inteiro do projeto de uma vez.
2. Localize o módulo relevante para a tarefa e leia só o `.ai/modules/<nome>.md` correspondente.
3. Leia o código-fonte completo apenas dos arquivos que for de fato editar.
4. Se a data em `Atualizado em` for anterior a mudanças recentes conhecidas naquele caminho (histórico do git, por exemplo), trate o resumo como desatualizado: reconfira no código antes de confiar nele.

## Manutenção (depois de qualquer mudança)

Antes de considerar a tarefa concluída — isso é parte da definição de "pronto", igual a rodar os testes, não um passo opcional:

1. Se a mudança alterou interface pública, dependências ou comportamento notável de um módulo mapeado, abra o `.ai/modules/<nome>.md` correspondente e atualize a seção afetada.
2. Atualize a linha `Atualizado em: <data> (commit: <hash>)`.
3. Se a mudança criou um módulo novo, removeu um existente, ou mudou uma dependência entre módulos, atualize também `.ai/map.md` (parágrafo do módulo e a tabela de dependências).
4. Nunca pule esse passo silenciosamente — se decidir não atualizar por algum motivo, diga isso explicitamente ao final da resposta.

## Regras

- Nunca leia o código inteiro do projeto de uma vez; siga sempre `.ai/map.md` → módulo específico → arquivo específico.
- Nunca escreva no manual algo que não foi verificado no código real — sem inferências não checadas.
- Mantenha cada arquivo de módulo curto (idealmente abaixo de 100 linhas); se crescer muito, é sinal de que o módulo deveria ser dividido em dois.
- Não use sintaxe específica de nenhuma ferramenta no manual — ele precisa ser lido por qualquer agente de código, não só por um.

<!-- project-knowledge-map · github.com/andrejeller · AJS / ALJS 2026 -->
