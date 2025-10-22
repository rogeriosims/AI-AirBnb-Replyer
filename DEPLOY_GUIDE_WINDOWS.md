# Guia de Análise e Deploy - Airbnb Auto-Reply Bot no Windows 10

Este documento fornece uma análise funcional completa do projeto e um guia detalhado para sua configuração e deploy em um ambiente de teste no Windows 10.

---

## 1. Análise Funcional do Sistema

Esta seção descreve o funcionamento do sistema, sua arquitetura, e avalia a eficácia e a robustez da abordagem utilizada.

### O Sistema Ainda Funciona?

**Resposta Curta:** Provavelmente não funcionará imediatamente e exigirá atualizações.

A automação web é, por natureza, frágil. Ela depende diretamente da estrutura do site alvo (neste caso, o Airbnb). Empresas atualizam seus sites constantemente, o que significa que os "seletores" (os identificadores que o código usa para encontrar botões, textos e caixas de mensagem, como `div[data-listrow='true']`) podem se tornar obsoletos rapidamente.

A arquitetura geral do projeto (extensão + backend + automação) ainda é perfeitamente válida e inteligente, mas o código que interage diretamente com o Airbnb (`airbnb_service/autosender.py`) precisará de manutenção para se alinhar com a versão mais recente do site.

### Quais os Prós e Contras?

Esta abordagem de automação tem vantagens e desvantagens claras.

**✅ Prós:**

*   **Autenticação Segura e Eficaz:** O uso de cookies para autenticação é um dos pontos mais fortes. Ele contorna a necessidade de armazenar senhas, ignora defesas de login comuns como CAPTCHA e Autenticação de Dois Fatores (2FA), e aproveita uma sessão de login já validada.
*   **Simulação de Comportamento Humano:** A automação com Playwright foi escrita para imitar um usuário real, com pausas aleatórias e digitação caractere por caractere. Isso reduz drasticamente a chance de ser detectado por sistemas anti-bot básicos.
*   **Arquitetura Modular e Limpa:** O projeto é bem organizado. A separação clara de responsabilidades — a extensão coleta, o backend gerencia e a automação executa — torna o código mais fácil de entender, depurar e manter.
*   **Controle e Monitoramento Remoto:** A integração com um bot do Telegram para notificações e comandos (`/start`, `/stop`) é uma excelente prática. Ela permite que o administrador saiba o que está acontecendo em tempo real e intervenha se necessário.

**❌ Contras:**

*   **Extrema Fragilidade (Manutenção Constante):** Este é o maior ponto fraco. Qualquer atualização no front-end do Airbnb pode quebrar a automação, exigindo que um desenvolvedor ajuste o código.
*   **Dependência de uma Sessão de Login Ativa:** Os cookies têm um tempo de vida útil. Quando expiram, o bot para de funcionar, e o usuário precisa fazer login manualmente no Airbnb e reenviar os cookies pela extensão.
*   **Complexidade na Configuração Inicial:** O setup não é trivial para um iniciante. Requer a configuração de um servidor, a criação de um túnel com Ngrok (ou uma alternativa), a configuração de variáveis de ambiente e a instalação de uma extensão em modo de desenvolvedor.

### Este Método é Efetivo Para Não Ser Detectado Como Bot?

**Sim, é uma abordagem muito mais efetiva do que métodos mais simples, mas não é 100% infalível.**

*   **Por que é efetivo?**
    1.  **Usa um Navegador Real:** Playwright controla uma instância real do Chromium, então todas as "pegadas" de um navegador moderno estão presentes.
    2.  **Evita a Tela de Login:** A maioria das detecções de bots ocorre durante o processo de login. Ao usar cookies, essa etapa crítica é pulada.
    3.  **Comportamento Humano:** A simulação de cliques e digitação torna o padrão de atividade menos robótico.

*   **Quais são os riscos?**
    *   Sistemas anti-bot mais sofisticados podem detectar "pegadas" deixadas pelas ferramentas de automação (como a variável `navigator.webdriver` no JavaScript do navegador, embora o Playwright tente mascarar isso).
    *   Análise de comportamento a longo prazo: Uma conta que responde a mensagens instantaneamente, 24 horas por dia, 7 dias por semana, pode levantar suspeitas. A lógica do bot precisaria ser refinada para operar apenas em horários "razoáveis".

**Conclusão da Análise:** A solução é arquitetonicamente sólida e inteligente para o problema que se propõe a resolver. Seu sucesso prático, no entanto, depende inteiramente da disposição para realizar manutenção contínua e da robustez dos sistemas de detecção do Airbnb.

---

## 2. Guia de Deploy e Configuração no Windows 10

Siga estas instruções passo a passo para configurar o ambiente e executar o projeto.

### Passo 1: Instalação dos Pré-requisitos

Antes de começar, você precisará de algumas ferramentas de desenvolvimento.

**a) Git:**
*   **O que é?** Um sistema de controle de versão para baixar o código do repositório.
*   **Como instalar:**
    1.  Acesse o site oficial: [git-scm.com/download/win](https://git-scm.com/download/win)
    2.  Baixe o instalador para Windows.
    3.  Execute o instalador e aceite as configurações padrão.

**b) Python 3.11:**
*   **O que é?** A linguagem de programação usada para o backend. É crucial usar a versão 3.11, como especificado no projeto.
*   **Como instalar:**
    1.  Acesse a página de downloads do Python: [python.org/downloads/windows/](https://www.python.org/downloads/windows/)
    2.  Procure por uma versão do Python 3.11.x e baixe o "Windows installer (64-bit)".
    3.  **Importante:** Na primeira tela da instalação, marque a caixa **"Add Python 3.11 to PATH"** antes de clicar em "Install Now".

**c) Node.js:**
*   **O que é?** Um ambiente para executar JavaScript. Embora não seja estritamente necessário para *rodar* a extensão, é uma boa prática tê-lo para futuras modificações.
*   **Como instalar:**
    1.  Acesse o site oficial: [nodejs.org/en/download/](https://nodejs.org/en/download/)
    2.  Baixe a versão LTS recomendada para Windows.
    3.  Execute o instalador e aceite as configurações padrão.

### Passo 2: Configuração do Backend (Servidor Python)

Nesta etapa, vamos baixar o código e preparar o ambiente Python.

**a) Clonar o Repositório:**
1.  Abra o **Prompt de Comando** (pesquise por `cmd` no Menu Iniciar).
2.  Navegue até uma pasta onde você deseja salvar o projeto (ex: `C:\Projetos`).
   ```cmd
   cd C:\Projetos
   ```
3.  Use o Git para clonar o repositório. **Substitua `URL_DO_REPOSITORIO` pela URL de onde você obteve o código** (por exemplo, a URL que você copia da página do projeto no GitHub).
   ```cmd
   git clone URL_DO_REPOSITORIO AirbnbBot
   cd AirbnbBot\bot
   ```

**b) Criar e Ativar um Ambiente Virtual:**
*   Um ambiente virtual isola as dependências do seu projeto.
1.  Ainda no `cmd`, dentro da pasta `bot`, execute:
   ```cmd
   python -m venv venv
   ```
2.  Ative o ambiente virtual:
   ```cmd
   venv\Scripts\activate
   ```
   *Você verá `(venv)` no início da linha do seu prompt, indicando que o ambiente está ativo.*

**c) Instalar as Dependências Python:**
1.  Com o ambiente virtual ativo, instale todas as bibliotecas necessárias com um único comando:
   ```cmd
   pip install -r requirements.txt
   ```
2.  O Playwright precisa baixar os navegadores que ele controla. Execute o seguinte comando:
   ```cmd
   playwright install
   ```

**d) Configurar as Variáveis de Ambiente:**
*   O sistema precisa de "segredos" (como tokens de API) para funcionar.
1.  Na pasta `bot`, crie um arquivo chamado `.env`.
2.  Abra o arquivo `.env` com um editor de texto (como o Bloco de Notas ou VS Code) e adicione o seguinte conteúdo:

   ```
   # .env

   # 1. Token do seu bot do Telegram (obtenha com o @BotFather no Telegram)
   BOT_TOKEN="SEU_TOKEN_AQUI"

   # 2. Seu ID de usuário do Telegram (obtenha com o @userinfobot no Telegram)
   ADMINS="SEU_ID_AQUI"

   # 3. (Opcional) Token da API da OpenAI para respostas inteligentes
   OPENAI_API_KEY="sk-SUA_CHAVE_DA_OPENAI_AQUI"
   ```
3.  Substitua os valores de exemplo (`SEU_TOKEN_AQUI`, etc.) pelas suas informações reais. Salve o arquivo.

### Passo 3: Configuração do Ngrok (Túnel para a Internet)

A extensão do Chrome precisa enviar dados para o seu servidor local. O Ngrok cria um túnel seguro que expõe seu servidor local à internet pública.

**a) Download e Instalação:**
1.  Crie uma conta no site oficial do Ngrok: [ngrok.com](https://ngrok.com/)
2.  Faça o download do executável para Windows.
3.  Descompacte o arquivo `ngrok.exe` em uma pasta de fácil acesso (ex: `C:\ngrok`).

**b) Autenticação:**
1.  No painel do Ngrok, copie seu "authtoken".
2.  Abra um **novo Prompt de Comando** e navegue até a pasta onde você salvou o `ngrok.exe`.
   ```cmd
   cd C:\ngrok
   ```
3.  Execute o comando de autenticação com o seu token:
   ```cmd
   ngrok config add-authtoken SEU_AUTHTOKEN_AQUI
   ```

**c) Iniciando o Túnel:**
1.  O servidor Python rodará na porta `8080`. Para iniciar o túnel, execute:
   ```cmd
   ngrok http 8080
   ```
2.  O Ngrok mostrará uma tela com várias informações. Procure pela linha `Forwarding` que tem um endereço terminando com `ngrok-free.app`. **Copie essa URL HTTPS.** Ela será usada na próxima etapa.

   *Exemplo: `Forwarding https://abcd-1234-5678.ngrok-free.app -> http://localhost:8080`*

   **Deixe esta janela do Ngrok aberta o tempo todo!** Se ela fechar, a URL para de funcionar.

### Passo 4: Configuração da Extensão do Chrome

Agora, precisamos dizer à extensão para qual URL ela deve enviar os cookies.

**a) Editar o Arquivo `popup.js`:**
1.  Navegue até a pasta da extensão: `AirbnbBot\extension\airbnb_cookie_sender`.
2.  Abra o arquivo `popup.js` com um editor de texto.
3.  Encontre a linha que diz:
   ```javascript
   const API_URL = "";
   ```
4.  Cole a URL HTTPS que você copiou do Ngrok dentro das aspas. **Importante:** Não adicione uma `/` no final.
   ```javascript
   const API_URL = "https://abcd-1234-5678.ngrok-free.app"; // Substitua pela sua URL
   ```
5.  Salve e feche o arquivo.

**b) Instalar a Extensão no Chrome:**
1.  Abra o Google Chrome.
2.  Navegue até o gerenciador de extensões. Digite `chrome://extensions` na barra de endereço.
3.  No canto superior direito, ative o **"Modo de desenvolvedor"**.
4.  Um novo menu aparecerá. Clique no botão **"Carregar sem compactação"**.
5.  Uma janela para selecionar uma pasta será aberta. Navegue até a pasta `AirbnbBot\extension\airbnb_cookie_sender` e clique em **"Selecionar pasta"**.
6.  A extensão "Airbnb Auto Replyer" aparecerá na sua lista de extensões.

### Passo 5: Execução e Teste do Sistema

Agora que tudo está configurado, vamos executar o sistema na ordem correta.

**a) Inicie o Backend:**
1.  Volte para o prompt de comando onde seu ambiente virtual `(venv)` está ativo (na pasta `AirbnbBot\bot`).
2.  Execute o servidor Python:
   ```cmd
   python main.py
   ```
3.  O servidor iniciará. Você verá mensagens indicando que o bot do Telegram está rodando e o servidor está ouvindo na porta 8080.

**b) Faça Login no Airbnb:**
1.  Abra o Google Chrome (com a extensão já instalada).
2.  Acesse [airbnb.com](https://www.airbnb.com/) e faça login na sua conta de anfitrião normalmente.

**c) Envie os Cookies pela Extensão:**
1.  Com o login feito, clique no ícone da extensão "Airbnb Auto Replyer" na barra de ferramentas do Chrome.
2.  Clique no botão **"Send Cookies & Start"**.

**d) Verifique o Funcionamento:**
1.  **Na Extensão:** A mensagem de status deve mudar para "✅ Отправлено ... cookies!".
2.  **No Terminal do Backend:** Você verá logs indicando que os cookies foram recebidos e salvos. Em seguida, o scheduler do Playwright será iniciado, e o bot começará a verificar suas mensagens.
3.  **No seu Telegram:** Você receberá uma mensagem do seu bot confirmando que os cookies foram atualizados e que o auto-reply foi iniciado.

**Pronto!** O sistema agora está em execução. O Playwright irá, em segundo plano, abrir um navegador, carregar seu perfil e começar a processar as mensagens do Airbnb. Se houver mensagens não lidas, ele tentará gerar e enviar uma resposta.
