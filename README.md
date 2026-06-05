# 💼 Cinthia Moreira — Portfólio Pessoal

Site de portfólio profissional desenvolvido com HTML, CSS e JavaScript puro.

---

## 📁 Estrutura de Pastas

```
cinthia-portfolio/
├── index.html          ← Página principal
├── css/
│   └── style.css       ← Todos os estilos
├── js/
│   └── script.js       ← Interatividades (menu, tema, formulário)
├── images/             ← Pasta para imagens (opcional)
└── README.md           ← Este arquivo
```

---

## ✅ Funcionalidades

- Navegação fixa com link ativo por seção
- Menu hambúrguer responsivo para mobile
- Animações de reveal ao fazer scroll
- Alternância de tema **claro / escuro** (salvo no localStorage)
- Formulário de contato com validação completa em JavaScript
- Simulação de envio com mensagem de confirmação
- Layout responsivo para mobile, tablet e desktop

---

## 🚀 Como publicar no GitHub Pages

### Passo 1 — Instale o Git e o VS Code

- Git: https://git-scm.com/downloads
- VS Code: https://code.visualstudio.com/

### Passo 2 — Configure o Git pela primeira vez

Abra o terminal no VS Code (Ctrl + `) e execute:

```bash
git config --global user.name "Cinthia Moreira"
git config --global user.email "cinthia_mc@outlook.com"
```

### Passo 3 — Inicialize o repositório local

Dentro da pasta `cinthia-portfolio`, execute:

```bash
git init
git add .
git commit -m "Primeiro commit: portfólio inicial"
```

### Passo 4 — Crie o repositório no GitHub

1. Acesse https://github.com e faça login
2. Clique em **"New repository"** (botão verde)
3. Nome sugerido: `cinthia-portfolio` (ou `meu-portfolio`)
4. Deixe como **Public**
5. **NÃO** marque "Add README" (já temos um)
6. Clique em **"Create repository"**

### Passo 5 — Conecte e envie o código

Copie os comandos que o GitHub mostrar. Será algo como:

```bash
git remote add origin https://github.com/SEU_USUARIO/cinthia-portfolio.git
git branch -M main
git push -u origin main
```

### Passo 6 — Ative o GitHub Pages

1. No repositório, vá em **Settings** → **Pages**
2. Em "Source", selecione **Deploy from a branch**
3. Branch: **main** | Pasta: **/ (root)**
4. Clique em **Save**
5. Aguarde 1-2 minutos e seu site estará em:
   **https://SEU_USUARIO.github.io/cinthia-portfolio/**

---

## 🔧 Como personalizar

- **Foto de perfil**: Salve uma imagem na pasta `images/` e substitua o bloco `.avatar-box` no HTML por uma tag `<img>`
- **Projetos**: Edite as `<article class="project-card">` no `index.html`
- **Links GitHub**: Substitua `cinthia_mc` pelo seu usuário real do GitHub

---

## 📞 Contato

- **Telefone:** (11) 99788-6832
- **E-mail:** cinthia_mc@outlook.com
