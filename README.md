# 🌾 Agro — Pesquisa de Campo

Site estático de pesquisa voltado ao produtor rural brasileiro. Desenvolvido em HTML e CSS puros, sem dependência de frameworks externos.

---

## 📋 Sobre o projeto

O **Agro** é uma página de formulário criada para coletar informações sobre propriedades rurais — tipo de atividade, uso de tecnologia, tamanho da terra, principais culturas e desafios enfrentados no campo.

O projeto foi concebido como um arquivo único, leve e de fácil distribuição, podendo ser aberto diretamente em qualquer navegador sem necessidade de servidor ou instalação.

---

## 🚀 Como usar

1. Clone este repositório:
   ```bash
   git clone https://github.com/seu-usuario/agro.git
   ```

2. Abra o arquivo no navegador:
   ```bash
   cd agro
   open agro.html        # macOS
   start agro.html       # Windows
   xdg-open agro.html    # Linux
   ```

Não é necessário instalar nada. Sem servidor, sem build, sem dependências.

---

## 📁 Estrutura

```
agro/
└── agro.html     # Página completa (HTML + CSS + JS inline)
└── README.md     # Este arquivo
```

---

## 📝 Perguntas do formulário

| # | Tipo | Pergunta |
|---|------|----------|
| 1 | Múltipla escolha (radio) | Principal tipo de atividade da propriedade |
| 2 | Múltipla escolha (checkbox) | Tecnologias utilizadas no campo |
| 3 | Seleção (select) | Tamanho aproximado da propriedade |
| 4 | Texto curto | Principal cultura ou produto comercializado |
| 5 | Texto longo | Maior desafio enfrentado atualmente |

---

## 🎨 Design

- **Tipografia:** Playfair Display (display) + Inter (corpo) — via Google Fonts
- **Paleta:**

| Nome | Hex |
|------|-----|
| Verde campo | `#2D5016` |
| Verde médio | `#4A7C2F` |
| Verde claro | `#7FB069` |
| Terra | `#C4843A` |
| Palha | `#F5EDD6` |
| Branco | `#FDFAF4` |

- **Layout:** responsivo, funciona em desktop e mobile
- **CSS:** variáveis nativas (`--var`), sem frameworks

---

## 🛠️ Tecnologias

- HTML5
- CSS3 (variáveis, flexbox, transições)
- JavaScript vanilla (apenas para feedback do botão de envio)

---

## 📌 Observações

- O formulário **não envia dados para nenhum servidor** — ao clicar em "Enviar respostas", apenas o estado visual do botão é alterado.
- Para integrar com um backend ou serviço como Formspree, basta adicionar `action` e `method` na tag `<form>` e remover o `handleSubmit`.

---

## 📄 Licença

Este projeto é de uso livre. Sem fins comerciais.
