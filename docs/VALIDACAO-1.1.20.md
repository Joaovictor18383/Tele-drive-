# TeleDrive 1.1.20 — abertura de fotos no celular

A abertura de fotos agora cancela chamadas de metadados MTProto, limita a espera por progresso, repete uma falha transitória uma vez e apresenta Tentar novamente quando necessário. A galeria pausa a busca das outras miniaturas enquanto o visualizador está aberto. Nenhuma senha, sessão ou arquivo existente é apagado.

O visualizador gera localmente uma cópia de exibição de até 2048 pixels em formatos suportados pelo ImageBitmap, com alternativa pelo decodificador do navegador. GIF e SVG mantêm a exibição pelo navegador. O arquivo original criptografado e seus bytes de download não são substituídos. URLs temporárias e bitmaps são liberados ao fechar ou trocar de arquivo. A verificação AES-GCM e o hash do original continuam obrigatórios.

## Testes executados

- `npm test`: 33 testes aprovados, incluindo cancelamento de fonte travada antes de começar, cancelamento da chamada de metadados do Telegram, limites de memória, integridade, criptografia, autenticação, transferências e isolamento entre contas.
- `npm run build:web`: TypeScript e build de produção aprovados.
- Navegador Chromium, desktop e toque móvel: upload criptografado no transporte de teste, abertura do original e pixels decodificados, espera travada reproduzida, erro delimitado, nova tentativa e rejeição de ciphertext adulterado.
- Tela móvel de 320 pixels sem ImageBitmap: foto original abriu pelo caminho alternativo e layout sem transbordamento horizontal.
- Android 15 nativo, execução 46181914685 do repositório privado, commit 7ca30c64825ca1e02c6531c78331c41b9093835e: abertura direta, janela única, seleção de arquivos, persistência de cookie/chave AES após encerramento, assinatura de atualização e rejeição de adulteração aprovados. O novo teste abriu o componente Preview real com JPEG criptografado pelo formato AES-GCM do projeto, recuperou uma falha transitória e confirmou pixels decodificados até 2048 px. Esse teste usa um arquivo controlado no APK debug, sem uma conta real do Telegram.
- O APK release 1.1.20 / 10120 preserva o pacote e o certificado original; não contém atividades nem arquivos dos testes debug.
- Instalador Windows gerado, sem instalação no PC do usuário. Manifesto assinado validado pelo atualizador nativo. Cinco arquivos enviados ao rascunho do release conferidos por SHA-256.
- Produção Vercel, commit 8eeda68ec669a1f2f34475476167976765ec80aa: READY. Login público, tema escuro móvel, limites da tela, módulo Telegram, módulo do visualizador corrigido, prioridade da galeria e proteção da API sem login verificados nas telas desktop e móvel.

## Limitações

Não foi possível testar o aparelho físico do usuário, nem todos os modelos de celular. Não foi repetido o login/upload com uma conta real do Telegram nesta rodada. Os testes locais usam dados e transporte controlados; a integração de produção continua sendo o cliente MTProto real, sem substituição.

O APK requer Android 7 ou superior e Android System WebView atualizado. Não há garantia para todos os celulares, formatos ou limites de memória. HEIC/TIFF e outros formatos sem decodificador compatível precisam de um aplicativo externo; originais acima de 64 MiB excedem o limite atual de visualização. Restrições de rede e da API Telegram continuam válidas. iPhone utiliza o site/PWA, sem APK iOS e sem teste em aparelho iOS nesta rodada.

A instalação de uma atualização Android depende da confirmação do sistema. Instale sobre a versão atual, sem desinstalar nem limpar dados.
