# ELIPSE DS

**App:** https://admpatosdeminas-hue.github.io/elipse-ds/  
**Primeira publicação pública:** 29 de dezembro de 2026.

O ELIPSE DS é um aplicativo web gratuito para organizar PDFs, com foco em documentos de RH. Ele reconhece documentos escaneados por OCR — folha de ponto, contracheque, VR e VT — e separa páginas por colaborador para revisão e geração de arquivos nomeados. Também junta e divide PDFs, comprime arquivos e corrige a rotação de páginas.

## Dados e perfis

Os PDFs são processados no navegador, sem envio para um servidor próprio. Cada navegador guarda seus perfis, histórico, colaboradores e configurações localmente. Esses dados não sincronizam entre pessoas ou aparelhos. A senha do perfil organiza o uso naquele navegador, mas não é uma conta central do site.

As bibliotecas de PDF, OCR e planilhas são carregadas de CDNs públicos, então o navegador precisa de internet.

## Google e busca por IA

O título, a descrição, o conteúdo público e os dados estruturados descrevem o app e suas funções. `robots.txt` permite o rastreamento e aponta para `sitemap.xml`. A propriedade foi verificada no Google Search Console, o sitemap foi enviado e a página inicial teve a indexação solicitada. No momento, o Search Console informa que não conseguiu ler o sitemap, embora o arquivo abra no endereço público. O Google ainda precisa rastrear e decidir se indexa a página; isso não garante aparecer para uma busca ou em respostas de IA.

## Atualizações

Substitua `index.html` na branch `main` e salve a alteração. O GitHub Pages publica a nova versão automaticamente. O repositório é público; não envie PDFs de RH, cadastros reais de colaboradores, senhas ou exportações de dados para ele.