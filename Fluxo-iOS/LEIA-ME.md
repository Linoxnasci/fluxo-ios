# Fluxo iOS — como gerar o .ipa

## Opção A: GitHub Actions (sem Mac)
1. Crie um repositório no GitHub e suba todo o conteúdo desta pasta (incluindo .github).
2. Aba Actions > "Build IPA" > Run workflow.
3. Ao terminar, baixe o artefato "Fluxo-ipa" (Fluxo.ipa, sem assinatura).

## Opção B: Mac com Xcode
brew install xcodegen && xcodegen generate && open Fluxo.xcodeproj
Selecione seu iPhone, configure seu Team em Signing e rode (Cmd+R).

## Instalar o .ipa sem assinatura no iPhone
- Sideloadly ou AltStore: assinam com seu Apple ID gratuito (validade de 7 dias, renovável).
- TrollStore (se seu iOS for compatível): instala sem expirar.
- Conta Apple Developer paga: assine e distribua via TestFlight.

## Editar o app
O app inteiro está em Fluxo/www/index.html. Altere, suba e rode o workflow de novo.
