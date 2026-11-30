# Caderno de Cordas – regras do projeto

App de estudos de violão e guitarra publicado no GitHub Pages. Tudo fica em um único `index.html` (HTML, CSS e JavaScript juntos), mais `sw.js` (modo offline), `manifest.webmanifest` e os ícones `icon-*.png`, todos soltos na raiz (sem pastas).

## A cada mudança
- Aumente o número em `const CACHE = "cordas-vN"` no `sw.js`, senão o celular continua mostrando a versão antiga.
- Teste o layout em telas de 360 e 390 px de largura: nada pode passar da margem nem ficar descentralizado.
- Mantenha o visual: fundo creme `#FAF3EA`, laranja `#FF6B00`, preto `#1B1612`, títulos em Anton e texto em Manrope, com modo claro e escuro.
- Textos da interface em português do Brasil.

## Não faça
- Não coloque no código o URL do Apps Script nem a chave de acesso. Eles ficam só no aparelho do usuário (tela Sincronização).
- Não remova a sincronização com a planilha nem mude o formato do estado salvo sem migrar os dados antigos.

## Sincronização
O app envia o progresso para a planilha “Caderno de Cordas – Progresso” por um Google Apps Script (`apps-script/Codigo.gs`), que fica dentro da planilha e não precisa estar no repositório.
