# SHADOWVERSE — compilação pelo celular (sem computador)

Este pacote inclui o projeto Android e um fluxo de compilação na nuvem. Você usará o navegador do celular para enviar o projeto ao GitHub; o GitHub compila o APK e disponibiliza o arquivo para baixar.

## O que você precisa
- Celular Android e navegador.
- Conta gratuita no GitHub: https://github.com/
- Internet para enviar o projeto e baixar o APK.

## Passo a passo pelo celular

### 1. Extraia o pacote
1. Baixe e extraia este ZIP usando o ZArchiver ou o gerenciador de arquivos.
2. Entre na pasta `shadowverse-android`.
3. Você verá `app`, `gradle`, `build.gradle`, `settings.gradle` e a pasta oculta `.github`.
   - Se o gerenciador não mostrar `.github`, ative a opção para mostrar arquivos ocultos.

### 2. Crie um repositório no GitHub
1. Abra https://github.com/ e entre/crie sua conta.
2. Toque no `+` e escolha **New repository**.
3. Dê o nome `shadowverse-aetherion`.
4. Marque **Public** (necessário para o fluxo gratuito mais simples) e toque em **Create repository**.

### 3. Envie os arquivos do projeto
1. No repositório vazio, escolha **Add file > Upload files**.
2. No seletor de arquivos do Android, selecione TODOS os arquivos e pastas que estão dentro de `shadowverse-android`, incluindo `.github`.
3. Se não conseguir selecionar pastas inteiras no celular, use a opção de enviar arquivos do navegador em modo computador. O ponto essencial é que `.github/workflows/build-apk.yml` também seja enviado.
4. Aguarde o envio terminar e toque em **Commit changes**.

Importante: os arquivos do projeto devem ficar na raiz do repositório. Ao abrir o repositório, você deve ver `app`, `.github`, `gradle`, `build.gradle` e `settings.gradle` no mesmo nível.

### 4. Inicie a compilação
1. Abra a aba **Actions** do repositório.
2. Se aparecer uma confirmação para habilitar workflows, confirme.
3. Selecione **Build Shadowverse APK**.
4. Toque em **Run workflow** e confirme em **Run workflow** novamente.
5. Aguarde o processo ficar verde (concluído). A primeira compilação pode levar alguns minutos.

### 5. Baixe e instale o APK
1. Abra a execução concluída.
2. Desça até **Artifacts**.
3. Toque em **Shadowverse-APK** para baixar o ZIP do artefato.
4. Extraia o ZIP baixado. Dentro estará `app-debug.apk`.
5. Toque no APK e siga a instalação do Android. Se o Android pedir autorização para instalar apps dessa fonte, autorize o navegador/gerenciador de arquivos usado por você.

## Se der erro
- Confirme que enviou a pasta `.github` e o arquivo `build-apk.yml`.
- Confirme que os arquivos `app`, `gradle`, `build.gradle` e `settings.gradle` estão na raiz do repositório, não dentro de outra pasta.
- Abra a execução que ficou vermelha e consulte a etapa marcada com X. Você pode me mandar uma captura de tela do erro para eu orientar a correção.

## Sobre o APK
Este processo gera um APK de depuração (`app-debug.apk`) para instalar e testar. O GitHub Actions compila o projeto em servidores na nuvem; o celular não precisa instalar Android Studio, Gradle ou SDK.
