# Relatórios de Manutenção

Aplicação estática para registrar ocorrências de manutenção, gerar mensagens formatadas para WhatsApp e consultar/editar o histórico salvo no navegador.

## Recursos

- Formulário responsivo em HTML5, CSS3 e JavaScript puro.
- Prévia da mensagem atualizada conforme os campos são preenchidos.
- Cálculo automático do tempo total, inclusive quando a ocorrência atravessa a meia-noite.
- Salvamento, listagem, pesquisa, edição e exclusão de relatórios usando `localStorage`.
- Botão para copiar o texto e botão para abrir o WhatsApp com a mensagem preenchida.
- Exemplo preenchido com os dados fornecidos como referência.
- Sem bibliotecas, fontes, APIs ou serviços externos.

## Executar localmente

Abra `index.html` em um navegador moderno. Para testar todos os recursos de compartilhamento e clipboard de forma mais consistente, use um servidor local ou publique a página em HTTPS.

## Publicar no GitHub Pages

1. Crie um repositório no GitHub.
2. Envie `index.html` para a raiz do repositório (o `README.md` é opcional).
3. Abra **Settings → Pages**.
4. Em **Build and deployment**, selecione **Deploy from a branch**.
5. Escolha a branch principal e a pasta `/ (root)`; salve.
6. Acesse a URL publicada pelo GitHub Pages.

## Armazenamento e privacidade

Os registros são gravados no `localStorage` do navegador e da origem (domínio) em que a página está aberta. Eles não são sincronizados entre dispositivos ou navegadores e não são enviados a um servidor. Limpar os dados do site ou o armazenamento do navegador pode apagar o histórico. Para preservar os registros, mantenha os dados do navegador ou implemente posteriormente uma rotina de exportação/backup.

O botão **Abrir WhatsApp** apenas abre o WhatsApp com o texto já preenchido; o envio final é feito pelo usuário no próprio WhatsApp.

## Acessibilidade

A interface inclui estrutura semântica, rótulos associados aos campos, campos obrigatórios nativos, navegação por teclado, indicador de foco visível, link para pular ao conteúdo, contraste reforçado e respeito à preferência por movimento reduzido. Ainda assim, recomenda-se validar o fluxo com os leitores de tela e dispositivos utilizados no ambiente de trabalho.
