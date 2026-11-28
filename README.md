<div align="center">
  <img src="docs/teledrive-logo.png" width="108" height="108" alt="Logotipo do TeleDrive">
  <h1>TeleDrive</h1>
  <p>Seus arquivos e fotos, criptografados no seu próprio Telegram.</p>
  <p>
    <a href="https://github.com/Joaovictor18383/Tele-drive-/releases/latest/download/Tele-Drive.exe"><strong>Baixar para Windows</strong></a> ·
    <a href="https://github.com/Joaovictor18383/Tele-drive-/releases/latest/download/Tele-Drive.apk"><strong>Baixar para Android</strong></a> ·
    <a href="https://cloudvault-web-nu.vercel.app/"><strong>Abrir no navegador</strong></a>
  </p>
</div>

## Versão 1.1.21

Downloads Android agora usam o seletor nativo do sistema e só concluem após confirmar a gravação. Instale o APK novo para receber esta correção. As fotos usam o original verificado e um cache limitado em memória para evitar downloads repetidos.

- **Fotos**: galeria com as imagens reais do cofre, organizada por data, com favoritos e pesquisa.
- Prévias locais de até **768 pixels**, recuperadas do original criptografado; tentativa automática para falhas temporárias e opção de tentar novamente.
- Arquivos e pastas, uploads, downloads, lixeira e bloco de notas criptografado.
- Bloqueio por inatividade desativado por padrão e login salvo com renovação durante o uso. O bloqueio manual e a revogação de dispositivos continuam disponíveis.
- Tema escuro no Android e interface adaptada ao celular.

## Downloads

| Plataforma | Arquivo |
| --- | --- |
| Windows 10/11 · 64 bits | [Tele-Drive.exe](https://github.com/Joaovictor18383/Tele-drive-/releases/latest/download/Tele-Drive.exe) |
| Android 7 ou superior | [Tele-Drive.apk](https://github.com/Joaovictor18383/Tele-drive-/releases/latest/download/Tele-Drive.apk) |
| Site | [TeleDrive Web](https://cloudvault-web-nu.vercel.app/) |

[Notas da versão e todos os arquivos](https://github.com/Joaovictor18383/Tele-drive-/releases/latest)

## Como atualizar

**Android:** abra o aplicativo e confirme a atualização quando ela aparecer. O Android pode pedir permissão para instalar desta origem. Se não aparecer, baixe o APK acima e instale por cima da versão atual, **sem desinstalar nem limpar os dados**. Versões anteriores a 1.1.13 precisam dessa instalação manual uma vez.

**Windows:** o aplicativo verifica atualizações assinadas ao abrir e aplica a versão baixada ao fechar. Também é possível executar o instalador mais recente. É necessário ter o Microsoft Edge WebView2 Runtime.

As melhorias da interface também são distribuídas pelo site. Os manifestos e o arquivo auxiliar presentes no release são necessários para os atualizadores; não é preciso abri-los manualmente.

## Sua conta e seus arquivos

Entre com seu nome e sua senha do TeleDrive. No primeiro uso do aparelho, autorize seu próprio Telegram pelo fluxo oficial disponível. O login do TeleDrive, a autorização Telegram e a senha mestra do cofre são proteções distintas.

Os arquivos são criptografados no aparelho e permanecem no Telegram da própria conta. A prévia maior das fotos fica somente em memória e não substitui o arquivo original. O Telegram ainda observa informações como horários e tamanhos aproximados. Os limites e as condições da API continuam aplicáveis.

Para reabrir o cofre sem repetir a senha mestra, marque **Desbloquear automaticamente neste aparelho** apenas em um dispositivo pessoal com bloqueio de tela. Sair, revogar a sessão ou apagar os dados locais pode exigir nova autenticação. Guarde a senha mestra e a chave de recuperação em local seguro.

## Documentação

- [Instalação, atualizações e permissões](docs/APLICATIVOS.md)
- [Testes e limitações da versão 1.1.21](docs/VALIDACAO-1.1.21.md)

Os diretórios de código anteriores neste repositório correspondem à implementação legada. Os instaladores atuais usam a edição web; não use instruções antigas como configuração de produção da edição atual.
