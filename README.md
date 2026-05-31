# 📚 Blog Técnico sobre Git - GitHub Flow

> Atividade Prática em Grupo: Estratégias de Branching  
> Componente Curricular: Git e Controle de Versão  
> IFPE - Instituto Federal de Pernambuco

---

## 📖 Sobre o Projeto

Este repositório contém um **blog técnico colaborativo** sobre Git, desenvolvido como atividade prática de ramificação (branching) utilizando a estratégia **GitHub Flow**.

O projeto demonstra na prática como funciona o desenvolvimento colaborativo com:
- ✅ Criação de branches de feature
- ✅ Pull Requests com revisão de código
- ✅ Code Review entre membros
- ✅ Merge e integração contínua

---

## 👥 Membros da Equipe

| Membro | GitHub | Feature |
|--------|--------|---------|
| Adriano Henrique | [@AMADS1989](https://github.com/AMADS1989) | `feature/home-and-setup` |
| Marco | [@Marcolino1pg](https://github.com/Marcolino1pg) | `feature/git-branching-guide` |
| Augusto | [@31pgaugusto](https://github.com/31pgaugusto) | `feature/git-workflow-examples` |

---

## 🔄 Estratégia: GitHub Flow

### O que é GitHub Flow?

GitHub Flow é uma estratégia de branching **simples e ágil**, ideal para times que fazem deploy contínuo. 

**Fluxo básico:**

```
main (sempre pronta para produção)
  ↑
  ├── feature/home-and-setup
  ├── feature/git-branching-guide
  └── feature/git-workflow-examples
  
Processo: Branch → Commit → Pull Request → Code Review → Merge
```

---

## 📋 Instruções para o Time

### 1️⃣ Clone o Repositório

```bash
git clone https://github.com/AMADS1989/branching-strategy-IFPE.git
cd branching-strategy-IFPE
```

### 2️⃣ Configure Git (primeira vez)

```bash
git config user.name "Seu Nome"
git config user.email "seu.email@ifpe.edu.br"
```

### 3️⃣ Crie Sua Branch de Feature

Cada membro deve criar sua própria branch a partir de `main`:

```bash
# Atualize main
git checkout main
git pull origin main

# Crie sua branch de feature
git checkout -b feature/seu-nome
# Exemplo:
# git checkout -b feature/home-and-setup
# git checkout -b feature/git-branching-guide
# git checkout -b feature/git-workflow-examples
```

### 4️⃣ Faça Suas Alterações

Trabalhe normalmente em sua branch:

```bash
# Edite arquivos
git add .
git commit -m "feat: descrição da alteração"
git push origin feature/seu-nome
```

### 5️⃣ Abra um Pull Request (PR)

1. Vá para [GitHub - branching-strategy-IFPE](https://github.com/AMADS1989/branching-strategy-IFPE)
2. Clique em **"Pull requests"** → **"New pull request"**
3. Selecione sua branch de feature
4. Adicione título e descrição
5. Clique em **"Create pull request"**

### 6️⃣ Code Review

Os colegas devem revisar seu PR:
- 👀 Ler o código
- 💬 Deixar comentários/sugestões
- ✅ Aprovar com "Approve"

### 7️⃣ Merge

Após aprovação, clique em **"Merge pull request"** para integrar na `main`.

---

## 📁 Estrutura do Projeto

```
branching-strategy-IFPE/
├── README.md                          # Este arquivo
├── index.html                         # Página inicial do blog
├── styles/
│   └── style.css                      # Estilos do blog
├── posts/
│   ├── 01-o-que-e-git.md             # Artigo: O que é Git
│   ├── 02-estrategias-branching.md    # Artigo: Estratégias de Branching
│   ├── 03-github-flow.md              # Artigo: GitHub Flow
│   └── 04-workflow-pratico.md         # Artigo: Workflow Prático
└── examples/
    ├── exemplo-branch.sh              # Script de exemplo
    └── github-flow-diagram.txt        # Diagrama do fluxo
```

---

## 🎯 Divisão de Tarefas

### 🏠 AMADS1989 - feature/home-and-setup
- **Objetivo:** Criar página inicial e estrutura do blog
- **Tarefas:**
  - ✅ Criar `index.html` com página inicial
  - ✅ Criar `styles/style.css` com estilização
  - ✅ Criar pasta `posts/` para artigos
  - ✅ Criar pasta `examples/` para exemplos
  - ✅ Documentar a estrutura do projeto

### 📖 Marcolino1pg - feature/git-branching-guide
- **Objetivo:** Criar guia técnico sobre estratégias de branching
- **Tarefas:**
  - ✅ Criar `posts/01-o-que-e-git.md`
  - ✅ Criar `posts/02-estrategias-branching.md`
  - ✅ Criar `posts/03-github-flow.md`
  - ✅ Adicionar links entre artigos

### 💡 31pgaugusto - feature/git-workflow-examples
- **Objetivo:** Criar exemplos práticos e diagramas
- **Tarefas:**
  - ✅ Criar `posts/04-workflow-pratico.md`
  - ✅ Criar `examples/exemplo-branch.sh`
  - ✅ Criar `examples/github-flow-diagram.txt`
  - ✅ Adicionar comandos Git na prática

---

## 🔑 Boas Práticas para Commits

### Formato de Mensagem de Commit

```
<tipo>: <descrição breve>

<descrição detalhada (opcional)>

Exemplos:
- feat: adicionar página inicial do blog
- docs: atualizar README com instruções
- style: melhorar CSS do header
- fix: corrigir link quebrado no navbar
```

### Tipos de Commit (Conventional Commits)

- `feat:` Nova funcionalidade
- `fix:` Correção de bug
- `docs:` Documentação
- `style:` Formatação, sem lógica
- `refactor:` Refatoração de código
- `test:` Adicionar testes
- `chore:` Tarefas de build, dependências

---

## 📋 Checklist para Code Review

Ao revisar um PR, verifique:

- [ ] O código está claro e bem documentado?
- [ ] Segue as convenções de nomenclatura?
- [ ] Há erros de digitação ou formatação?
- [ ] Os commits têm mensagens descritivas?
- [ ] O trabalho está completo conforme a feature?
- [ ] Funciona sem quebrar o projeto?

**Comentários úteis:**
```
✅ Aprovado - Ótimo trabalho!
💭 Sugestão: Considere adicionar...
🐛 Encontrei um problema: ...
📝 Pequeno ajuste: ...
```

---

## 🔗 Links Úteis

- [Git Documentation](https://git-scm.com/doc)
- [GitHub Flow Guide](https://guides.github.com/introduction/flow/)
- [Conventional Commits](https://www.conventionalcommits.org/)
- [GitHub - Colaborando com PRs](https://docs.github.com/en/pull-requests)

---

## 📅 Timeline da Atividade

| Data | Atividade |
|------|-----------|
| Início | Criação do repositório e configuração inicial |
| Semana 1 | Criação das branches e início das features |
| Semana 2 | Abertura dos Pull Requests |
| Semana 3 | Code Review e ajustes |
| 2 de junho | Merge final e apresentação |

---

## 📞 Contato

Em caso de dúvidas sobre Git ou GitHub:
- Consulte a documentação oficial
- Converse com seus colegas de grupo
- Peça orientação ao professor

---

**Data de Criação:** 31 de maio de 2026  
**Data de Entrega:** 2 de junho de 2026, 19:30  
**Estratégia:** GitHub Flow  
**Status:** Em Desenvolvimento 🚀

