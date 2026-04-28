# Bruno Chipelo Growth Marketing — Landing Page

Landing page institucional usada como **company website** na aplicação para o Google Ads API Developer Token.

URL final (após deploy): `https://<usuario>.github.io/<nome-repo>/`

## Deploy no GitHub Pages (passo a passo)

### 1. Criar repositório novo no GitHub

1. Acessar https://github.com/new
2. **Repository name:** `bruno-chipelo-growth` (ou qualquer nome — vai virar parte da URL)
3. **Public** (obrigatório para Pages gratuito)
4. NÃO marcar "Add README" — já temos um
5. Criar repositório

### 2. Conectar a pasta local e fazer push

No PowerShell, dentro de `c:\dev\growth-automation\landing-page`:

```powershell
git init
git add index.html README.md
git commit -m "feat: landing page institucional"
git branch -M main
git remote add origin https://github.com/<seu-usuario>/<nome-repo>.git
git push -u origin main
```

### 3. Ativar GitHub Pages

1. No repositório no GitHub: **Settings** → **Pages** (menu lateral esquerdo)
2. Em **Source**, selecionar:
   - Branch: `main`
   - Folder: `/ (root)`
3. Clicar **Save**
4. Aguardar 1-2 minutos. A URL aparece no topo da mesma página: `https://<seu-usuario>.github.io/<nome-repo>/`

### 4. Validar antes de submeter ao Google

Abrir a URL e confirmar:
- [ ] Página carrega sem erros
- [ ] Seção "Google Ads API — Use Case" está visível
- [ ] Toggle Português/English funciona
- [ ] CNPJ e e-mail aparecem na seção Contato

## Reenvio do formulário Google Ads API

Após a URL estar no ar, reenviar o formulário com:

| Campo | Valor |
|---|---|
| **Company name** | Bruno Chipelo Growth Marketing |
| **Company website** | `https://<seu-usuario>.github.io/<nome-repo>/` |
| **Contact email** | bruno.adwords1@gmail.com |
| **API use case** | (copiar texto da seção em inglês da LP) |

## Domínio próprio (opcional, futuro)

Se quiser plugar `brunogrowth.com.br` ou similar:
1. Comprar domínio no Registro.br
2. No GitHub: Settings → Pages → Custom domain
3. Adicionar registro CNAME apontando para `<usuario>.github.io`

Não é necessário para a aprovação do Google — a URL `.github.io` é aceita.
