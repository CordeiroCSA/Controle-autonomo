# Controle Autônomo — pacote PWA preparado para Android

Este pacote contém o protótipo web instalável (PWA), com ícones Android adicionados e cache offline atualizado.

## Arquivos
- `index.html`: aplicativo.
- `manifest.webmanifest`: identidade e configurações PWA, incluindo ícones 192x192 e 512x512.
- `sw.js`: cache offline dos arquivos essenciais.
- `icon-192.png` e `icon-512.png`: ícones do aplicativo.

## Próximos passos
1. Hospedar o conteúdo da pasta `controle_autonomo_v1` em um endereço HTTPS.
2. Abrir o endereço no Chrome Android e testar a instalação PWA.
3. Informar o endereço no https://www.pwabuilder.com/ para gerar o pacote Android.
4. Para publicar na Google Play, preparar o pacote Android App Bundle (AAB), assinatura, ficha da loja, política de privacidade e cumprir os requisitos vigentes do Google Play.

## Importante
- Esta versão continua sendo um PWA; ainda não é um APK.
- Os dados financeiros permanecem no armazenamento local do navegador/aparelho.
- Faça exportações periódicas do backup JSON. Não desinstale ou limpe os dados do navegador antes de exportar.
- O ícone `maskable` usa o mesmo PNG do ícone normal; valide o recorte na ferramenta de empacotamento.
