---
title: Neovim como IDE para Python e Ciência de Dados
draft: false
tags:
  - python
  - cienciadedados
  - linux
  - vim
created: 2026-12-30 09:55
modified: 2026-12-30 09:55
---
# Contextualização

Durante muito tempo utilizei o Spyder como ambiente de desenvolvimento para Python. Uma das características que mais me interessam nesse tipo de IDE é a possibilidade de desenvolver código de maneira interativa: executar uma linha ou um conjunto de linhas, inspecionar os resultados e continuar trabalhando com os objetos que permanecem na memória do interpretador.

Resolvi construir um ambiente semelhante no Neovim, aproveitando a possibilidade de trabalhar diretamente no terminal, a linguagem de edição do Vim e a integração com os ambientes Conda que já utilizo nas minhas atividades de pesquisa em ciência de dados e geotecnologias.

O objetivo não é reproduzir toda a interface do Spyder, mas preservar a computação interativa sem abrir mão das vantagens de um editor modal. Não quero depender de células delimitadas por `# %%`: quero selecionar livremente o trecho de código que pretendo executar.

Esta nota registra a configuração que montei no Arch Linux, testada com o Neovim 0.13.0 em dezembro de 2026.

# Componentes da stack

| Componente | Função |
| --- | --- |
| [Neovim](https://neovim.io/) | Editor de código modal |
| [LazyVim](https://www.lazyvim.org/) | Distribuição e configuração do Neovim |
| [lazy.nvim](https://github.com/folke/lazy.nvim) | Gerenciamento de plugins |
| [Conda](https://docs.conda.io/) | Gerenciamento de ambientes Python e dependências |
| [IPython](https://ipython.org/) | Interpretador interativo persistente |
| [iron.nvim](https://github.com/Vigemus/iron.nvim) | Comunicação entre o editor e o REPL |
| [Pyright](https://github.com/microsoft/pyright) | Análise estática, tipos e recursos de linguagem |
| [Ruff](https://docs.astral.sh/ruff/) | Linting, formatação e organização de imports |

```mermaid
flowchart TD
    A[Terminal Zsh] --> B[Ambiente Conda ativo]
    B --> C[Neovim / LazyVim]
    C --> E[iron.nvim]
    C --> F[Pyright e Ruff]
    E --> G[IPython]
```

# Instalação do Neovim e do LazyVim

No Arch Linux, os pacotes básicos podem ser instalados com:

```bash
sudo pacman -S neovim git ripgrep fd
```

A instalação do LazyVim parte de seu repositório de configuração inicial. Em uma máquina que já possui configuração do Neovim, é necessário fazer backup antes de substituí-la.

```bash
# Em uma instalação sem configuração preexistente:
git clone https://github.com/LazyVim/starter ~/.config/nvim
rm -rf ~/.config/nvim/.git
nvim
```

O primeiro carregamento instala os plugins. A versão disponível nos repositórios do Arch pode diferir da versão registrada nesta nota. Para os requisitos e procedimentos atualizados, consultar a [documentação de instalação do LazyVim](https://www.lazyvim.org/installation).

# Suporte a Python

O LazyVim disponibiliza configurações adicionais chamadas Extras. Para ativá-las, executar dentro do Neovim:

```vim
:LazyExtras
```

Ativar `lang.python`. Na configuração atual, também estão habilitados os extras de JSON, Markdown, PHP, R e TOML.

O arquivo `~/.config/nvim/lazyvim.json` registra essas escolhas:

```json
{
  "extras": [
    "lazyvim.plugins.extras.lang.json",
    "lazyvim.plugins.extras.lang.markdown",
    "lazyvim.plugins.extras.lang.php",
    "lazyvim.plugins.extras.lang.python",
    "lazyvim.plugins.extras.lang.r",
    "lazyvim.plugins.extras.lang.toml"
  ],
  "install_version": 8,
  "news": {
    "NEWS.md": "11866"
  },
  "version": 8
}
```

Os campos de versão e notícias são gerenciados pelo LazyVim; não é necessário reproduzi-los manualmente em instalações futuras.

## LSP, Pyright e Ruff

O Language Server Protocol (LSP) permite que o editor se comunique com servidores de linguagem, oferecendo recursos como diagnósticos, navegação entre definições e informações sobre objetos. Na configuração que testei, Pyright e Ruff estão ativos.

Para verificar os servidores associados ao buffer Python atual:

```vim
:LspInfo
```

O Pyright analisa o código sem executá-lo. O Ruff complementa essa análise com verificações de estilo, imports e outras regras de linting. A execução efetiva do código é responsabilidade do interpretador Python, não do LSP.

# Integração com o Conda

A maneira mais simples de garantir que o Neovim e o IPython utilizem o ambiente desejado é ativar o Conda **antes** de abrir o editor.

```bash
cd /caminho/do/projeto
conda activate sobre2026
nvim .
```

O Neovim herda o ambiente do processo que o iniciou. O iron.nvim, por sua vez, procura o executável `ipython` no `PATH` herdado. Assim, não preciso fixar o caminho de um interpretador na configuração Lua para cada projeto.

É necessário que o IPython esteja instalado no ambiente utilizado:

```bash
conda install -c conda-forge ipython
```

Para verificar o ambiente antes de abrir o editor:

```bash
echo "$CONDA_PREFIX"
command -v python
command -v ipython
```

Dentro do REPL, posso conferir o interpretador efetivamente utilizado:

```python
import sys
print(sys.executable)
```

A ativação do Conda garante o ambiente herdado pelo REPL, mas não comprova por si só que o Pyright resolveu todas as dependências a partir desse mesmo interpretador. Caso haja problemas de resolução de imports, é necessário verificar também a configuração do servidor de linguagem.

# Computação interativa com iron.nvim

REPL é a sigla para *Read-Eval-Print Loop*. Trata-se de um ambiente interativo que lê uma instrução, executa-a, apresenta o resultado e aguarda a próxima instrução. Os objetos criados permanecem disponíveis durante a sessão.

O iron.nvim permite enviar código diretamente do buffer do Neovim para esse interpretador. Minha configuração utiliza o IPython em uma divisão vertical à direita do editor.

## Configuração

Criar o arquivo `~/.config/nvim/lua/plugins/iron.lua`:

```lua
return {
  {
    "Vigemus/iron.nvim",
    ft = { "python" },
    config = function()
      local iron = require("iron.core")
      local view = require("iron.view")

      iron.setup({
        config = {
          scratch_repl = true,

          repl_definition = {
            python = {
              command = { "ipython", "--no-autoindent" },
              format = require("iron.fts.common").bracketed_paste,
            },
          },

          repl_open_cmd = view.split.vertical.botright(80),
        },

        keymaps = {
          toggle_repl = "<leader>rr",
          restart_repl = "<leader>rR",
          send_line = "<leader>rl",
          visual_send = "<leader>rs",
          send_file = "<leader>rf",
          interrupt = "<leader>ri",
          exit = "<leader>rq",
        },

        highlight = {
          italic = true,
        },

        ignore_blank_lines = true,
      })
    end,
  },
}
```

Algumas escolhas dessa configuração:

- `ft = { "python" }`: carrega o plugin para arquivos Python.
- `ipython --no-autoindent`: desabilita a indentação automática do interpretador para evitar interferências no código enviado pelo editor.
- `bracketed_paste`: utiliza o mecanismo de colagem delimitada, importante para o envio de blocos com múltiplas linhas.
- `view.split.vertical.botright(80)`: abre o REPL à direita, com largura solicitada de 80 colunas.
- `ignore_blank_lines`: ignora linhas vazias no envio de código.

## Atalhos

No LazyVim, a tecla `<leader>` é, por padrão, a barra de espaço.

| Atalho | Ação |
| --- | --- |
| `<leader>rr` | Abrir ou alternar a visualização do REPL |
| `<leader>rR` | Reiniciar o REPL |
| `<leader>rl` | Executar a linha atual |
| `<leader>rs` | Executar o trecho selecionado no modo visual |
| `<leader>rf` | Enviar o arquivo inteiro |
| `<leader>ri` | Interromper a execução |
| `<leader>rq` | Encerrar o REPL |

Para executar várias linhas, posso usar `V` para iniciar uma seleção visual por linhas, ampliar a seleção com os movimentos do Vim e pressionar `Espaço`, `r`, `s`.

## Exemplo de uso

```python
import pandas as pd

areas = pd.DataFrame({
    "classe": ["Floresta", "Pastagem", "Agricultura"],
    "area_ha": [120, 80, 50],
})

areas["proporcao"] = areas["area_ha"] / areas["area_ha"].sum()
```

Posso executar primeiro o import, depois a criação do DataFrame e, finalmente, o cálculo da proporção. No IPython, posso consultar `areas`, `areas.info()` ou qualquer outro objeto criado durante a sessão.

É importante lembrar que a execução interativa pode produzir um estado diferente daquele obtido ao executar o script do início ao fim. Para verificar a reprodutibilidade, reinicio o REPL e executo o arquivo completo.

# Ajustes nos diagnósticos do Pyright

Durante o trabalho com Pandas, encontrei diagnósticos que não correspondiam a erros efetivos de execução. Em particular, problemas associados à indexação e ao acesso a atributos de objetos cuja estrutura é determinada dinamicamente.

Optei por desabilitar duas categorias de diagnósticos, preservando as demais verificações do Pyright.

Arquivo `~/.config/nvim/lua/plugins/python-lsp.lua`:

```lua
return {
  {
    "neovim/nvim-lspconfig",
    opts = {
      servers = {
        pyright = {
          settings = {
            python = {
              analysis = {
                diagnosticSeverityOverrides = {
                  reportIndexIssue = "none",
                  reportAttributeAccessIssue = "none",
                },
              },
            },
          },
        },
      },
    },
  },
}
```

Essa escolha é um compromisso: reduz o ruído durante o desenvolvimento científico, mas também pode ocultar erros reais dessas duas categorias. Não equivale a corrigir a tipagem do código.

## Organização de imports com Ruff

Quando o Ruff apresenta o diagnóstico `I001`, a ordem ou a formatação dos imports não corresponde às regras configuradas. Para visualizar a alteração proposta sem modificar o arquivo:

```bash
ruff check --select I001 --diff script.py
```

Para aplicar apenas a correção dessa regra:

```bash
ruff check --select I001 --fix script.py
```

Esses comandos pressupõem que o executável `ruff` esteja disponível no terminal. O diagnóstico pode depender das configurações específicas do projeto, portanto não convém assumir uma ordem universal de imports.

# Estrutura dos arquivos de configuração

A configuração atual é bastante pequena:

```text
~/.config/nvim/lua/
├── config
│   ├── autocmds.lua
│   ├── keymaps.lua
│   ├── lazy.lua
│   └── options.lua
└── plugins
    ├── example.lua
    ├── iron.lua
    └── python-lsp.lua
```

Os arquivos `options.lua` e `keymaps.lua` permanecem sem personalizações, contendo apenas os comentários do template. Os dois arquivos de plugins apresentados nesta nota concentram os ajustes específicos que fiz para o trabalho científico.

# Fluxo de trabalho

O procedimento cotidiano é bastante simples:

```bash
cd /caminho/do/projeto
conda activate sobre2026
nvim .
```

Abro um arquivo Python, inicio o REPL com `<leader>rr` e passo a executar linhas ou seleções conforme desenvolvo o código.

# Referências

- [Documentação do Neovim](https://neovim.io/doc/)
- [Documentação do LazyVim](https://www.lazyvim.org/)
- [LazyVim — extra de Python](https://www.lazyvim.org/extras/lang/python)
- [iron.nvim](https://github.com/Vigemus/iron.nvim)
- [IPython](https://ipython.readthedocs.io/)
- [Pyright](https://github.com/microsoft/pyright)
- [Ruff](https://docs.astral.sh/ruff/)
- [Conda](https://docs.conda.io/)
