# TeleDrive 1.1.19 — abertura direta no Android

A alteração remove a tela intermediária com Abrir o cofre e Usar sessão antiga. O componente de lançamento original continua existindo para preservar os atalhos instalados, mas encaminha automaticamente para `/entrar` na janela interna e termina sua própria atividade.

Uma janela WebView já aberta é retomada ao tocar novamente no ícone. Não há limpeza de cookies, IndexedDB, sessão Telegram ou chaves do cofre. O atualizador reinicia somente seu estado de aviso e passa a usar a atividade WebView como anfitriã, sem criar um diálogo na atividade que está sendo encerrada.

O identificador do pacote e o certificado Android são preservados. Não há alteração funcional na versão Windows e nenhuma instalação foi executada no PC do usuário nesta rodada.

## Verificações

- Verificações automáticas do projeto aprovadas para o commit e0bd39019188f8e9a5743b62f989580bd7114dab.
- Instalador Windows compilado com autoteste de abertura aprovado e manifesto de atualização validado.
- O teste Android 15 exige abertura direta no formulário, ausência dos dois botões antigos e uma única atividade WebView ao retornar pelo ícone. A execução e seus resultados serão registrados após a conclusão.

Os testes nativos usam um emulador, sem acesso ao celular físico do usuário. A atualização do APK ainda depende da confirmação do Android. Caso o Android System WebView esteja ausente, a aplicação apresenta somente a orientação de erro necessária, em vez de falhar silenciosamente.

A primeira execução nativa (46174169608) encontrou ERR_NAME_NOT_RESOLVED no emulador. A atividade interna abriu a URL /entrar, mas o teste não foi aprovado porque a página não carregou. A preparação do teste foi ajustada para aguardar resolução DNS antes do lançamento, sem alterar o código funcional do APK, e a execução 46175039055 foi iniciada para repetir a validação.

## Resultado final

A repetição 46175039055, para o commit 91b0699d4312136d7a7ccf8c6bd49b70cdafb6be, foi aprovada. O atalho original abriu diretamente o formulário de login no Android 15, sem os botões da tela intermediária. Reabrir pelo ícone retomou uma única atividade WebView. Os testes de seleção de arquivo, persistência de cookie e chave AES após encerramento do processo e assinatura do atualizador também passaram.

A repetição gerou um APK unsigned idêntico ao da primeira compilação; somente o teste de rede mudou. APK 1.1.19 / 10119 assinado com o certificado original e sem os componentes de teste no release. Os arquivos de atualização foram preparados e conferidos por SHA-256.
