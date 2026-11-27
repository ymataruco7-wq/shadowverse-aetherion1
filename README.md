# Shadowverse: Aetherion — projeto Android 0.3.0

Este pacote contém o projeto-fonte Android completo do protótipo. O jogo é executado em uma `WebView` local; não precisa de servidor nem de conexão com a internet durante a partida.

## Conteúdo implementado

- 10 classes iniciais: Guerreiro, Mago, Arqueiro, Assassino, Paladino, Necromante, Bárbaro, Sacerdote, Caçador e Monge.
- 10 especializações por classe (100 no total). As duas primeiras de cada classe começam liberadas; as outras abrem por nível permanente ou total de abates.
- 10 classes/despertares lendários: Avatar de Kael, Deus do Vazio, Fênix Primordial, Rei das Almas, Senhor do Tempo, Dragão Ancestral, Soberano Celestial, Deus da Destruição, Guardião das Dimensões e Tecelão do Destino.
- Desbloqueios por conquistas, com possibilidade de assumir o poder durante uma partida ou selecionar um despertar já conquistado no Arquivo Lendário.
- Combate corpo a corpo e à distância, inimigos comuns e chefes, projéteis, orbes de XP, evolução, partículas e HUD.
- Salvamento local de nível permanente, abates, chefes e despertares por `localStorage`.
- Controles de toque e teclado, orientação horizontal e modo imersivo.

## Requisitos para compilar

1. Android Studio atualizado.
2. Android SDK Platform 35 instalado pelo SDK Manager.
3. JDK 17 (o Android Studio normalmente já oferece um JBR compatível).
4. Gradle 8.9 instalado uma vez para gerar o arquivo binário do Gradle Wrapper que não acompanha este pacote.
5. Internet na primeira sincronização para baixar o Gradle e o Android Gradle Plugin 8.7.3.

## Preparar e compilar no computador

1. Extraia o ZIP em uma pasta do computador.
2. Instale o Gradle 8.9 e confirme que o comando `gradle --version` funciona no terminal.
3. Abra o terminal dentro da pasta `shadowverse-android` (a pasta que contém `settings.gradle`) e execute `gradle wrapper --gradle-version 8.9`. Isso cria `gradle/wrapper/gradle-wrapper.jar` localmente.
4. Abra essa pasta no Android Studio e aguarde a sincronização. Se solicitado, instale o Android SDK Platform 35 e selecione JDK 17 em **Settings > Build, Execution, Deployment > Build Tools > Gradle > Gradle JDK**.
5. Para gerar o APK de teste, use **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
6. O APK de depuração ficará normalmente em `app/build/outputs/apk/debug/app-debug.apk`.
7. Copie o APK para o celular e instale.

## Compilar pelo terminal

Depois de gerar o Wrapper no passo 3, com JDK 17 e Android SDK configurados, execute na pasta do projeto:

```bash
./gradlew assembleDebug
```

No Windows:

```bat
gradlew.bat assembleDebug
```

O APK será gerado em `app/build/outputs/apk/debug/app-debug.apk`.

## Teste rápido

- Abra o jogo e selecione uma das 10 classes.
- Escolha uma especialização liberada.
- Mova o personagem e ataque; derrote inimigos e recolha as orbes roxas.
- Ao cumprir um requisito lendário, aceite o despertar ou escolha “Agora não”. Despertares já conquistados podem ser selecionados no Arquivo Lendário.
- O progresso é salvo localmente neste dispositivo. Limpar os dados do app ou desinstalá-lo pode apagar esse progresso.

## Observações desta versão

- Esta é uma versão jogável de protótipo, não um RPG comercial final. Arte, áudio, mapas adicionais, inventário/equipamentos, missões e balanceamento ainda podem ser ampliados.
- A estrutura e os arquivos-fonte foram preparados, mas não foi possível executar uma compilação Android neste ambiente porque Android SDK/Gradle não estão instalados. O Gradle Wrapper binário deve ser gerado localmente com o passo 3 acima antes da primeira compilação. A primeira compilação deve ser feita no Android Studio com os requisitos acima.
- Para alterar o jogo, edite `app/src/main/assets/index.html`. A camada Android está em `app/src/main/java/com/shadowverse/aetherion/MainActivity.java`.


## Compilar somente pelo celular

Consulte o arquivo `README-CELULAR.md`. Ele explica como enviar o projeto ao GitHub pelo navegador do Android e gerar o APK automaticamente na nuvem usando GitHub Actions. O fluxo está em `.github/workflows/build-apk.yml`.
