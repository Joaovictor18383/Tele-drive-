# TeleDrive 1.1.21 — download no Android

O aplicativo Android agora recebe o arquivo por uma ponte WebMessage restrita à página principal de https://cloudvault-web-nu.vercel.app. O usuário escolhe o destino pelo ACTION_CREATE_DOCUMENT. A gravação usa blocos de até 64 KiB e uma fila de disco dedicada. A confirmação de fim só é enviada depois que OutputStream.close termina. Erros e cancelamentos rejeitam a operação; a limpeza tenta remover somente o documento parcial criado pela operação.

O fluxo existente continua descriptografando e autenticando os blocos no dispositivo. Caso a verificação final falhe, o destino recebe cancelamento. Não há intermediário externo para o arquivo. A sessão Telegram e os dados locais existentes são preservados.

APKs anteriores sem a ponte nativa não marcam novos downloads como concluídos: a interface orienta atualizar o aplicativo/WebView ou abrir no Chrome.

## Verificações executadas

- `npm test`: 34 testes aprovados, incluindo bytes preservados, limite de blocos e falha na confirmação de gravação.
- `npm run build:web`: TypeScript e build de produção aprovados.
- Instalador Windows 1.1.21 gerado e manifesto assinado verificado pelo atualizador nativo. Nenhuma instalação foi feita no PC nesta rodada.
- Android 15 nativo: execução 46187214010 (commit 02d539a97f431b476fcbe03a0ab21a7e9f8c9f3b) aprovada. O seletor abriu, o teste confirmou Salvar e os bytes reais foram conferidos em /sdcard/Download/tele-drive-download-check.zip (DOWNLOAD_BYTES_OK). O APK foi assinado com o certificado original; manifesto e arquivo serão conferidos novamente no download público.

## Limitações

A correção nativa exige instalar o APK novo. O Android pede confirmação de instalação e autorização para o documento escolhido. Neste momento, apenas um documento pode estar aberto para salvamento nativo; uma segunda escolha simultânea informa que há um download em andamento. Não há promessa de concluir tarefas após fechar o aplicativo. Se um provedor não permitir remover um documento parcial, ele pode precisar ser removido pelo usuário.

Os testes usam um emulador Android 15, arquivos controlados e verificações de bytes. Não houve teste no celular físico do usuário nem novo login com sua conta real do Telegram nesta rodada. A seleção do destino expõe o arquivo descriptografado aos aplicativos autorizados para esse local.

Referência da API de origem restrita: https://developer.android.com/reference/androidx/webkit/WebViewCompat#addWebMessageListener(android.webkit.WebView,java.lang.String,java.util.Set,androidx.webkit.WebViewCompat.WebMessageListener)

As execuções 46185165765 e 46186063002 não validaram o salvamento: a página de teste inline gerava um estado WebView de aproximadamente 1,6 MB e o Android encerrava a atividade com TransactionTooLargeException ao abrir o seletor. A página de teste foi convertida em assets de depuração. A execução 46186921660 falhou ao compilar o primeiro carregador de teste, que usava uma extensão indisponível na versão da biblioteca. O carregador foi ajustado; a execução final acima foi aprovada. Os componentes e assets de teste não são incluídos no APK release.
