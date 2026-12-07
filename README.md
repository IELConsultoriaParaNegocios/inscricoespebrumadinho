# 🔗 Link de redirecionamento com GitHub Pages

Este repositório gera um **link fixo** que leva direto para um formulário (Survey123, Forms etc.).

Ele serve para divulgar um endereço curto e estável, inclusive em QR codes. Se o formulário mudar, basta trocar o destino aqui e o link divulgado continua funcionando.

**Como funciona:** o repositório tem um único arquivo `index.html`, que redireciona o visitante para o link do formulário. O GitHub Pages publica esse arquivo em um endereço público.

---

## 📋 Passo a passo para criar um novo link

### 1. Criar o repositório

1. Entre no GitHub com a conta **IELConsultoriaParaNegocios** (ou com uma conta que tenha acesso a ela).
2. Clique no **+** (canto superior direito) → **New repository**.
3. Preencha:
   - **Owner:** `IELConsultoriaParaNegocios`
   - **Repository name:** nome curto, **em minúsculas, sem acento e sem espaço**, por exemplo `inscricoespebbetim`.
     > ⚠️ Esse nome vai fazer parte do link final.
   - **Visibility:** **Public**. O GitHub Pages gratuito só funciona em repositório público.
   - Não é necessário marcar *Add a README*.
4. Clique em **Create repository**.

### 2. Criar o arquivo `index.html`

1. No repositório vazio, clique em **creating a new file** (ou **Add file → Create new file**).
2. No campo do nome, digite exatamente: **`index.html`**
3. Cole o modelo abaixo.
4. Substitua `COLE_AQUI_O_LINK_DO_FORMULARIO` pelo link do formulário. Ele aparece em **3 lugares**.
5. Substitua `NOME DO FORMULÁRIO` pelo nome da inscrição. Ele aparece em **2 lugares**.

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="refresh" content="0; url=COLE_AQUI_O_LINK_DO_FORMULARIO">

    <title>NOME DO FORMULÁRIO</title>

    <script>
        window.location.href = "COLE_AQUI_O_LINK_DO_FORMULARIO";
    </script>
</head>
<body>
    <p>
        Redirecionando para NOME DO FORMULÁRIO...
        Caso não aconteça automaticamente,
        <a href="COLE_AQUI_O_LINK_DO_FORMULARIO">
            clique aqui
        </a>.
    </p>
</body>
</html>
```

6. Clique em **Commit changes...** → **Commit changes**.

### 3. Ativar o GitHub Pages

1. No repositório, vá em **Settings** (⚙️).
2. No menu lateral, clique em **Pages**.
3. Em **Build and deployment**:
   - **Source:** `Deploy from a branch`
   - **Branch:** `main` e pasta `/ (root)`
4. Clique em **Save**.

### 4. Pegar e testar o link

1. Aguarde de 1 a 2 minutos e recarregue a página **Settings → Pages**.
2. No topo vai aparecer **"Your site is live at..."** com o link. O formato é:

   ```
   https://ielconsultoriaparanegocios.github.io/NOME-DO-REPOSITORIO/
   ```

3. Abra o link em uma **aba anônima** e confira se ele leva direto ao formulário.

---

## ✏️ Como trocar o destino de um link já existente

1. Abra o repositório e clique no arquivo `index.html`.
2. Clique no ícone de lápis (✏️ **Edit this file**).
3. Troque o link nos **3 lugares**.
4. Clique em **Commit changes...** → **Commit changes**.

O endereço do GitHub **não muda**, então links e QR codes já divulgados continuam valendo. A atualização pode levar alguns minutos por causa do cache.

---

## 🛠️ Problemas comuns

| Problema | O que fazer |
|---|---|
| O link dá erro 404 | Confira se o arquivo se chama exatamente `index.html`, em minúsculas, e se o Pages está ativado na branch `main`. |
| A opção Pages não aparece ou não salva | Verifique se o repositório está **Public**. |
| O link ainda abre o formulário antigo | Aguarde alguns minutos e teste em aba anônima. |
| Quero saber se a publicação terminou | Veja a aba **Actions**. O deploy *pages build and deployment* com ✅ verde indica que está publicado. |

---

## ✅ Checklist rápido

- [ ] Repositório criado como **Public**, com nome curto e sem acento
- [ ] Arquivo `index.html` criado com o link trocado nos 3 lugares
- [ ] Pages ativado em **Settings → Pages** (`main` / `root`)
- [ ] Link testado em aba anônima
