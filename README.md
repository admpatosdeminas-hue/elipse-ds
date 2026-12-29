# ELIPSE DS — versão web

Esta pasta contém a edição estática do ELIPSE DS pronta para GitHub Pages.

## Como funciona

- O app abre sem um servidor de aplicação ou banco compartilhado.
- Na primeira abertura, cada navegador cria seu próprio perfil local. O perfil e a senha ficam guardados nesse navegador; não são contas válidas em outros aparelhos.
- Histórico, colaboradores e configurações também são locais. Limpar os dados do navegador pode apagá-los. Use as opções de exportação do app para manter uma cópia de segurança.
- Os PDFs são lidos e processados no navegador. O app não envia os arquivos para um servidor próprio. As bibliotecas de PDF, OCR e planilhas são carregadas de CDNs públicos, então o navegador precisa de internet para usá-las.
- A tela de perfil local serve para organizar o uso no aparelho. Ela não é uma barreira de segurança para uma conta central nem protege o app contra alguém com acesso ao navegador.

## Publicar no GitHub Pages

1. Crie um repositório chamado `elipse-ds` no GitHub e deixe-o público.
2. Envie `index.html`, `.nojekyll` e este `README.md` para a raiz do repositório.
3. Abra **Settings → Pages**.
4. Em **Build and deployment**, escolha **Deploy from a branch**.
5. Selecione a branch `main` e a pasta `/(root)`, depois salve.
6. O GitHub mostrará o endereço publicado, normalmente `https://SEU-USUARIO.github.io/elipse-ds/`.

O GitHub Pages gratuito exige um repositório público. Isso torna o código da página visível a qualquer pessoa. Não envie PDFs, cadastros reais de colaboradores, senhas ou exportações de dados para esse repositório.

## Atualizações

Para atualizar o app, substitua `index.html` no repositório e salve a alteração em `main`. O GitHub Pages publica a nova versão automaticamente. Não coloque backups nem PDFs de RH no repositório.
