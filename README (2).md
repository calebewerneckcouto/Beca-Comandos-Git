# Git e GitHub: guia de comandos

Resumo dos principais comandos de Git e do que cada um faz. Material de estudo baseado nos capítulos **Introdução ao Git e GitHub** e **Resolvendo problemas comuns** (Formação Desenvolvedor Moderno, DevSuperior).

> Nos comandos, troque o que está entre `< >` e os nomes `seuusuario` e `seurepositorio` pelos seus dados.

## Sumário

1. [Conceitos básicos](#1-conceitos-básicos)
2. [Configuração inicial](#2-configuração-inicial-uma-vez-por-computador)
3. [Primeira versão de um projeto no GitHub](#3-salvar-a-primeira-versão-de-um-projeto-no-github)
4. [Salvar uma nova versão](#4-salvar-uma-nova-versão)
5. [Clonar um projeto](#5-clonar-um-projeto-existente)
6. [Ver estado, diferenças e histórico](#6-ver-estado-diferenças-e-histórico)
7. [Navegar entre versões (checkout, HEAD)](#7-navegar-entre-versões)
8. [Arquivo .gitignore](#8-arquivo-gitignore)
9. [Resolvendo problemas comuns](#9-resolvendo-problemas-comuns)
10. [Editor VIM](#10-quando-o-editor-vim-abrir)
11. [Tabela-resumo](#11-tabela-resumo)

---

## 1. Conceitos básicos

| Termo | Significado |
|---|---|
| **Git** | Sistema de versionamento: registra as modificações de um projeto em versões chamadas *commits*. |
| **GitHub** | Serviço online que hospeda repositórios Git remotos. Tem interface web, perfil social e funciona como portfólio. Alternativas: GitLab e Bitbucket. |
| **Repositório** | Projeto controlado pelo Git. |
| **Repositório remoto** | Cópia "oficial" do projeto, guardada num servidor (por exemplo, no GitHub). |
| **Repositório local** | Cópia do projeto no seu computador, onde você faz as alterações e os commits. |
| **Commit** | Uma versão salva do projeto. Cada commit tem um código único. |
| **Stage** | Área de preparação: os arquivos que entrarão no próximo commit (adicionados com `git add`). |
| **Branch** | Linha de desenvolvimento. O branch principal costuma se chamar `main`. |
| **Remote** | Apelido para o endereço do repositório remoto. O padrão é `origin`. |
| **HEAD** | O último commit do branch atual. |

### Ciclo de trabalho

```
arquivos modificados  --git add-->  stage  --git commit-->  repositório local  --git push-->  repositório remoto
                                                            repositório local  <--git pull--  repositório remoto
```

---

## 2. Configuração inicial (uma vez por computador)

### Identificação

```bash
git config --global user.name "Seu nome"
git config --global user.email "Seu email de cadastro do GitHub"
git config --list
```

| Comando | O que faz |
|---|---|
| `git config --global user.name "..."` | Define o nome que aparecerá nos seus commits. |
| `git config --global user.email "..."` | Define o email dos commits. Use o mesmo email da sua conta do GitHub. |
| `git config --list` | Lista as configurações atuais para você conferir. |

### Chave SSH

O GitHub não aceita mais autenticação só com usuário e senha. Com SSH, você cadastra quais computadores podem acessar o GitHub em seu nome. São dois passos:

1. Gerar uma chave SSH no seu computador.
2. Cadastrar a chave pública no GitHub (**Settings → SSH and GPG keys → New SSH key**).

```bash
ssh-keygen -t ed25519 -C "seu-email@exemplo.com"   # gera a chave (ENTER para aceitar os padrões)
cat ~/.ssh/id_ed25519.pub                           # mostra a chave pública para copiar no GitHub
ssh -T git@github.com                               # testa a conexão
```

### Windows: ver arquivos ocultos

Em **Opções do Explorador de Arquivos**, desmarque *Ocultar as extensões dos tipos de arquivos conhecidos* e marque *Mostrar arquivos, pastas e unidades ocultas*. Assim a pasta `.git` e o arquivo `.gitignore` ficam visíveis.

---

## 3. Salvar a primeira versão de um projeto no GitHub

Primeiro, crie um repositório vazio no github.com. Depois, dentro da pasta do projeto:

```bash
git init
git add .
git commit -m "Mensagem explicativa"
git branch -M main
git remote add origin git@github.com:seuusuario/seurepositorio.git
git push -u origin main
```

| Comando | O que faz |
|---|---|
| `git init` | Transforma a pasta atual num repositório Git (cria a pasta oculta `.git`). |
| `git add .` | Coloca no stage todos os arquivos novos e modificados da pasta. |
| `git commit -m "msg"` | Cria uma nova versão (commit) com os arquivos do stage e uma mensagem descritiva. |
| `git branch -M main` | Renomeia o branch atual para `main`. |
| `git remote add origin <url>` | Associa o repositório local ao remoto, com o apelido `origin`. |
| `git push -u origin main` | Envia os commits para o remoto. O `-u` grava `origin main` como padrão, e daí em diante basta usar `git push`. |

---

## 4. Salvar uma nova versão

```bash
git status
git add .
git commit -m "Mensagem explicativa"
git push
```

| Comando | O que faz |
|---|---|
| `git status` | Mostra o que mudou: arquivos modificados, novos e os que já estão no stage. |
| `git add .` | Adiciona as mudanças ao stage. Para adicionar só um arquivo, use `git add <arquivo>`. |
| `git commit -m "msg"` | Salva a versão no repositório local. |
| `git push` | Envia os commits locais para o repositório remoto. |

---

## 5. Clonar um projeto existente

```bash
git clone git@github.com:seuusuario/seurepositorio.git
# ...faça as alterações...
git add .
git commit -m "Mensagem explicativa"
git push
```

| Comando | O que faz |
|---|---|
| `git clone <url>` | Baixa uma cópia completa do repositório remoto, com todo o histórico, para o seu computador. O remote `origin` já vem configurado. |

---

## 6. Ver estado, diferenças e histórico

| Comando | O que faz |
|---|---|
| `git status` | Estado atual dos arquivos (modificados, no stage, não rastreados). |
| `git diff` | Mostra as diferenças, linha a linha, nos arquivos modificados que ainda não estão no stage. Dica: o VS Code mostra essas diferenças graficamente. |
| `git log` | Histórico completo de commits (código, autor, data e mensagem). |
| `git log --oneline` | Histórico resumido, um commit por linha. |

> Para sair da tela do `git log`, aperte `q`.

---

## 7. Navegar entre versões

`git checkout` muda temporariamente os arquivos do projeto para o estado de um commit ou branch.

```bash
git checkout <código do commit>   # vai para um commit específico
git checkout HEAD~1               # vai para o penúltimo commit
git checkout main                 # volta para o último commit do branch main
```

| Referência | Significado |
|---|---|
| `<código>` | Código do commit (aparece no `git log`). Os primeiros caracteres já bastam. |
| `HEAD` | Último commit do branch atual. |
| `HEAD~1` | Penúltimo commit. |
| `HEAD~2` | Antepenúltimo commit. |
| `HEAD~N` | N commits antes do HEAD. |

> **Importante:** antes de voltar para o último commit, confira se não há arquivos modificados. Se você mudou algo sem querer, desfaça com os comandos da [seção 9.2](#92-desfazer-modificações-não-salvas).

---

## 8. Arquivo .gitignore

O `.gitignore` lista o que o Git **não** deve salvar. Ele costuma ficar na pasta principal do repositório, mas também pode existir em subpastas.

O que normalmente vai no `.gitignore`:

| Tipo | Exemplos |
|---|---|
| Arquivos compilados | `*.class`, `out/`, `bin/`, `target/` |
| Bibliotecas externas | `node_modules/` |
| Configurações da IDE | `.vscode/`, `.idea/` |
| Arquivos do sistema | `.DS_Store` (Mac), `Thumbs.db` (Windows) |

Exemplo para um projeto Java no IntelliJ:

```gitignore
# Compilados
out/
bin/
target/
*.class

# IDE
.idea/workspace.xml
.idea/shelf/
.vscode/

# Sistema
.DS_Store
Thumbs.db
```

---

## 9. Resolvendo problemas comuns

### 9.1 Remover arquivos da área de stage

```bash
git status
git reset
```

`git reset` tira do stage tudo o que foi adicionado com `git add`. As modificações continuam nos arquivos.

### 9.2 Desfazer modificações não salvas

```bash
git status
git reset          # tira os arquivos do stage
git clean -df      # apaga arquivos e pastas novos (não rastreados)
git checkout -- .  # descarta as modificações nos arquivos rastreados
```

O resultado é o projeto de volta ao estado do último commit.

### 9.3 Desfazer o último commit (mantendo as alterações)

```bash
git status
git reset --soft HEAD~1
```

Apaga o último commit, mas as modificações continuam nos arquivos e no stage. Serve, por exemplo, para corrigir a mensagem ou incluir algo que faltou.

### 9.4 Deletar commits e também as modificações ⚠️

> **Atenção: ação destrutiva!** O que for apagado não volta.

```bash
git status
git reset --hard HEAD~1                  # volta ao estado do penúltimo commit
git reset --hard <código do commit>      # volta ao estado de um commit específico
```

Apaga os commits posteriores ao commit escolhido **e** as alterações nos arquivos.

### 9.5 Atualizar o repositório local em relação ao remoto

```bash
git status
git pull <nome do remote> <nome do branch>
# exemplo:
git pull origin main
```

`git pull` baixa os commits novos do remoto e os junta ao seu repositório local.

### 9.6 Push rejeitado

O Git não deixa enviar um push se o seu repositório local está **atrasado** em relação ao remoto, ou seja, se alguém (ou você, por outro computador) enviou commits que você ainda não tem. A solução é atualizar primeiro e depois enviar:

```bash
git pull origin main
git push
```

### 9.7 Resolver conflito

Um conflito acontece quando o `pull` (ou um merge) encontra alterações diferentes nas mesmas linhas. O Git marca os trechos assim:

```
<<<<<<< HEAD
sua versão
=======
versão que veio do remoto
>>>>>>> <código do commit>
```

Para resolver:

1. Analise o código-fonte.
2. Edite o arquivo, deixando a versão correta e apagando as marcações `<<<<<<<`, `=======` e `>>>>>>>`.
3. Faça um novo commit:

```bash
git add .
git commit -m "Resolve conflito"
git push
```

### 9.8 Sobrescrever o histórico no GitHub ⚠️

> **Atenção: ação destrutiva!** Apaga do remoto os commits que você não tem no local.

```bash
git push -f <nome do remote> <nome do branch>
# exemplo:
git push -f origin main
```

O `-f` (*force*) força o remoto a ficar igual ao seu repositório local. Normalmente é usado depois de um `git reset`.

### 9.9 Apontar o projeto para outro repositório remoto

```bash
git remote set-url origin git@github.com:seuusuario/seurepositorio.git
git remote -v    # confere o endereço atual
```

Troca o endereço do remote `origin`, por exemplo quando você clonou um projeto de outra pessoa e quer salvá-lo no seu GitHub.

---

## 10. Quando o editor VIM abrir

O VIM pode abrir no terminal quando você:

- faz um commit sem `-m "mensagem"`;
- faz um merge de três vias (por exemplo, num `git pull` que precisa juntar históricos).

| Objetivo | Teclas |
|---|---|
| Entrar no modo de edição (para digitar a mensagem) | `i` |
| Sair **salvando** | `ESC`, depois `:wq` e `ENTER` |
| Sair **descartando** | `ESC`, depois `:q!` e `ENTER` |

---

## 11. Tabela-resumo

| Comando | Significado |
|---|---|
| `git config --global user.name "..."` | Define o nome do autor dos commits |
| `git config --global user.email "..."` | Define o email do autor dos commits |
| `git config --list` | Lista as configurações |
| `git init` | Cria um repositório na pasta atual |
| `git clone <url>` | Copia um repositório remoto para o computador |
| `git status` | Mostra o estado dos arquivos |
| `git add .` | Coloca todas as mudanças no stage |
| `git add <arquivo>` | Coloca um arquivo específico no stage |
| `git commit -m "msg"` | Cria uma nova versão |
| `git branch -M main` | Renomeia o branch atual para main |
| `git remote add origin <url>` | Associa o repositório remoto |
| `git remote set-url origin <url>` | Troca o endereço do repositório remoto |
| `git remote -v` | Mostra os remotes configurados |
| `git push -u origin main` | Primeiro envio, definindo o padrão |
| `git push` | Envia commits para o remoto |
| `git pull origin main` | Traz os commits do remoto |
| `git diff` | Mostra as diferenças nos arquivos modificados |
| `git log` | Histórico completo |
| `git log --oneline` | Histórico resumido |
| `git checkout <commit>` | Vai temporariamente para um commit |
| `git checkout main` | Volta para o último commit do branch main |
| `git reset` | Tira os arquivos do stage |
| `git clean -df` | Apaga arquivos e pastas não rastreados |
| `git checkout -- .` | Descarta as modificações nos arquivos |
| `git reset --soft HEAD~1` | Desfaz o último commit, mantendo as alterações |
| `git reset --hard HEAD~1` | ⚠️ Apaga o último commit e as alterações |
| `git reset --hard <commit>` | ⚠️ Volta tudo ao estado de um commit |
| `git push -f origin main` | ⚠️ Força o remoto a ficar igual ao local |

---

## Links úteis

- Download do Git: https://git-scm.com/downloads
- Download do VS Code: https://code.visualstudio.com/download
- Exemplos de projetos com `.gitignore`:
  - https://github.com/acenelio/composition1-java
  - https://github.com/acenelio/dsmovie
