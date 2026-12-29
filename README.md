# ELIPSE DS

**App:** https://admpatosdeminas-hue.github.io/elipse-ds/

Organize PDFs de RH no navegador. O ELIPSE DS reconhece Folha de Ponto, Contracheque, VR e VT, revisa orientação e separa páginas por colaborador.

## Dados e perfis

O app é estático: não tem servidor de aplicação nem banco compartilhado. Cada navegador cria seus perfis locais e guarda ali histórico, colaboradores e configurações. Esses dados não sincronizam entre pessoas ou aparelhos. A senha local organiza o uso no aparelho, mas não é uma conta central do site.

Os PDFs são processados no navegador, sem envio para um servidor próprio. As bibliotecas de PDF, OCR e planilhas são carregadas de CDNs públicos, então o navegador precisa de internet.

## Google e mecanismos de busca

`robots.txt` permite o rastreamento e aponta para `sitemap.xml`. A página contém título, descrição e URL canônica em português. O sitemap ajuda o Google a descobrir o endereço, mas não garante indexação nem posição nos resultados.

Para pedir rastreamento e acompanhar a indexação, adicione `https://admpatosdeminas-hue.github.io/elipse-ds/` como propriedade de prefixo de URL no Google Search Console, confirme a propriedade e envie `https://admpatosdeminas-hue.github.io/elipse-ds/sitemap.xml`.

## Atualizações

Substitua `index.html` na branch `main` e salve a alteração. O GitHub Pages publica a nova versão automaticamente. O repositório é público; não envie PDFs de RH, cadastros reais de colaboradores, senhas ou exportações de dados para ele.
