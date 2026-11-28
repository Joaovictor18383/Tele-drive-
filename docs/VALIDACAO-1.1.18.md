# Validação do TeleDrive 1.1.18

Preparação em 28/11/2026.

- `npm test`: 30 testes passaram. Cobrem contas, cookies persistentes, renovação, isolamento e revogação; autorização Telegram com provedores controlados; criptografia e integridade; transferências; galeria, cancelamento e limite do cache.
- `npm run build:web`: TypeScript e build de produção aprovados.
- Na preparação da mesma implementação, Chromium em layouts desktop e Android: prévia derivada do original com 768 pixels, proporção preservada, recuperação de miniatura inválida, falha transitória, tentativa manual e decodificador alternativo aprovados.
- Galeria com 1.001 imagens: virtualização verificada nos dois layouts.
- Login e autorização cifrada sobreviveram à reinicialização do processo do navegador nos dois perfis; logout explícito foi respeitado. O salto simulado de 45 minutos não bloqueou o cofre com a configuração padrão.
- As prévias da conta do usuário foram confirmadas como carregadas na instalação local 1.1.17, sem regravar originais ou índice.

## Limitações

Os testes automatizados usam transporte isolado; não equivalem a um novo upload real pela conta Telegram. Os testes móveis de interface usam perfil Android no navegador e os testes nativos foram executados em emulador Android 15. Não houve acesso ao Xiaomi físico. Imagens acima do limite de geração ou sem decodificador compatível podem exigir abertura do original. Atualizações Android exigem confirmação do sistema e certificado compatível. O instalador Windows valida atualização por manifesto próprio, sem certificado Authenticode.

## Resultados de publicação

- GitHub: workflow de verificações 46171152368 aprovado; compilação e testes Android 46171152749 aprovados para o código daca556b2d8c80ce00e0b8aa5362174e0fd7c2df.
- Android 15: atalho antigo abriu a tela nativa e a página pública; seletor abriu, cancelou, reabriu e retornou nome e bytes ao formulário. Cookies e chave AES não exportável persistiram após force-stop. Assinatura válida aceita e adulteração rejeitada. O seletor foi testado com arquivo de teste, sem novo envio pela conta Telegram do usuário.
- APK 1.1.18 / 10118: assinatura v2/v3 e certificado original confirmados. Componentes de teste não estão no APK de release.
- Manifestos de Android e Windows validados; conteúdo alterado rejeitado. O teste do atualizador Windows aguardou o processo encerrar, validou SHA-256 e iniciou o instalador de teste.
- Vercel: implantação de produção dpl_FE6DJtEhkLfzYN7SQaPsfN9oTeNR em READY. Site público verificado em desktop e perfil Android: entrada, ausência de rolagem horizontal, tema escuro móvel, módulo Telegram, galeria de 768 pixels e bloqueio da API para visitante sem conta. CSP presente e service worker contendo a galeria nova.

- Release público v1.1.18 liberado como mais recente. APK, instalador, alias do atualizador e os dois manifestos foram baixados pelas URLs públicas e coincidiram com os SHA-256 locais. O atualizador Windows aceitou o manifesto e o instalador públicos.
