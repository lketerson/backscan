# BackScan no Windows

Este documento descreve como usar o BackScan em Windows sem alterar a documentação original do Ubuntu.

O projeto é um app interno que coleta a localização do navegador e envia os dados para o backend Node.js, que por sua vez repassa a mensagem ao Telegram.

## Requisitos

- Windows 10 ou Windows 11
- Node.js 16 ou superior
- Git para Windows
- Navegador moderno com permissão de localização habilitada
- Opcional: ngrok para expor o servidor local durante testes

## 1. Instalar os pré-requisitos

Baixe e instale o Node.js e o Git pelos sites oficiais.

Depois, abra o PowerShell e confira as versões:

```powershell
node -v
npm -v
git --version
```

## 2. Clonar o repositório

```powershell
git clone https://github.com/PedroHBessa/backscan.git
cd backscan
```

## 3. Instalar as dependências

```powershell
npm install
```

## 4. Verificar a configuração do backend

O backend fica em `server.js` e escuta na porta `8088`.

Antes de rodar em produção interna, revise os dados do Telegram configurados no arquivo para garantir que o bot e o chat estejam corretos.

## 5. Configurar o Telegram

Para o envio das mensagens funcionar, você precisa de um bot e do ID do chat ou grupo.

1. No Telegram, abra o contato [@BotFather](https://t.me/BotFather).
2. Envie o comando `/newbot` e siga as instruções para criar o bot.
3. Anote o token gerado pelo BotFather.
4. Adicione o bot ao grupo ou identifique o chat que vai receber as mensagens.
5. Envie uma mensagem no chat ou grupo para gerar atividade.
6. Acesse a API do Telegram com o token do bot e localize o `chat_id` nas atualizações recebidas.

Depois disso, ajuste os valores configurados em `server.js` para usar o token e o `chat_id` corretos do seu ambiente.

## 6. Iniciar o servidor

```powershell
npm start
```

Se tudo estiver certo, o terminal vai mostrar que o servidor está rodando na porta `8088`.

## 7. Ajustar o frontend

O arquivo `index.html` envia a localização para o endpoint `/send-location`.

Se o servidor estiver fora da máquina local, atualize a URL do `fetch` para apontar para o endereço público correto.

## 8. Testar com ngrok

Se quiser testar o fluxo completo no Windows:

1. Baixe e extraia o ngrok.
2. Autentique sua conta no PowerShell:

```powershell
ngrok config add-authtoken SEU_AUTHTOKEN
```

3. Exponha a porta do backend:

```powershell
ngrok http 8088
```

4. Copie a URL pública gerada e use essa URL no `fetch` do `index.html`.

## 9. Usar o sistema

1. Deixe o backend rodando com `npm start`.
2. Abra o `index.html` no navegador.
3. Permita o acesso à localização quando o navegador solicitar.

Se o ambiente estiver correto, os dados serão enviados ao servidor e encaminhados ao Telegram.

## Estrutura do projeto

- `index.html`: interface web
- `server.js`: servidor Express que recebe a localização e envia a mensagem ao Telegram
- `styles.css`: estilos da interface
- `package.json`: dependências e scripts

## Observações

- O navegador só envia localização mediante permissão do usuário.
- Como este é um app interno, mantenha o repositório e os acessos controlados pela equipe.
- Se for necessário trocar porta, bot ou chat, faça o ajuste em `server.js`.