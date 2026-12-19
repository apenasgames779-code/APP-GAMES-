# GAMER NEWS

Aplicativo Android nativo para acompanhar notícias de jogos, descobrir jogos gratuitos e promoções e reunir recursos de comunidade gamer.

> **Estado do projeto:** este repositório contém o código-fonte Android. A presença de uma tela ou de uma camada de integração não significa que um serviço externo já esteja configurado ou operacional. Consulte a matriz abaixo antes de distribuir o aplicativo.

## Tecnologias

- Kotlin
- Jetpack Compose e Material 3
- Gradle Kotlin DSL
- Room e DataStore para dados locais
- Retrofit e OkHttp para comunicação HTTP
- Coil para carregamento de imagens
- Google Credential Manager / Google Identity
- Steam OpenID
- Integração opcional com backend próprio para LivePix

## Funcionalidades encontradas no código

- Feed de notícias e telas de notícias, pesquisa e itens salvos.
- Catálogo de jogos gratuitos, ofertas e resolução de lojas/links.
- Preferências de idioma e serviço de tradução.
- Fluxo de conexão com Google e Steam.
- Área de apoio LivePix com o link oficial `https://livepix.gg/legends789`.
- Modelos, catálogo de países/jogos, moderação local e telas de comunidade.
- Rascunhos locais de salas e convites, perfil social local, favoritos e salas silenciadas.
- Notificações e sincronização agendada.

## O que ainda exige trabalho ou configuração externa

- **Comunidade online:** o código atual mantém preferências e rascunhos no dispositivo. O chat, a presença online, as salas compartilhadas, convites globais e sincronização entre usuários exigem backend e autenticação/autorização no servidor. A interface informa quando o backend é necessário; não apresenta participantes ou mensagens fictícias.
- **XP e ranking global:** não foi encontrada uma implementação de XP/leaderboard global neste código. É necessário criar regras e persistência no backend para evitar manipulação local.
- **Google:** configure o OAuth Web Client ID e os recursos correspondentes no Google Cloud/Firebase.
- **Steam:** valide o fluxo OpenID e os callbacks em um ambiente de teste antes de publicar.
- **LivePix:** o link externo está configurado. Cobranças dinâmicas e confirmação automática exigem backend HTTPS próprio e validação de webhook. Segredos LivePix nunca devem ser colocados no APK.
- **Notícias e ofertas:** a disponibilidade depende das APIs/feeds externos e da conectividade. Verifique limites, termos e disponibilidade de cada fonte.

## Abrir no Android Studio

1. Baixe ou clone este repositório.
2. Abra a pasta raiz no Android Studio.
3. Aguarde a sincronização do Gradle e a instalação dos componentes Android solicitados.
4. Configure os serviços externos somente quando forem necessários.
5. Execute a variante `debug` em um dispositivo ou emulador.

## Configuração local

Copie `.env.example` para `.env` e preencha somente configurações não secretas que o app precisa receber, por exemplo:

```properties
GOOGLE_WEB_CLIENT_ID=seu-web-client-id.apps.googleusercontent.com
LIVEPIX_BACKEND_BASE_URL=https://seu-backend-https.example
```

Não envie `.env`, arquivos de assinatura, tokens ou segredos para o GitHub. Para integrações que usam credenciais privadas, mantenha-as exclusivamente no backend.

O projeto usa o plugin Google Services com estratégia de aviso quando `google-services.json` não está presente. Recursos Firebase que dependem de configuração válida não funcionarão até que o arquivo correto seja adicionado localmente (e mantido fora de um repositório público, se contiver configuração sensível conforme a política do projeto).

## Gerar APK de depuração

No Android Studio, selecione **Build > Build Bundle(s) / APK(s) > Build APK(s)**.

Ou no terminal, com Android SDK e Java configurados:

```bash
./gradlew assembleDebug
```

O APK de depuração normalmente será gerado em:

```text
app/build/outputs/apk/debug/app-debug.apk
```

A assinatura de depuração é apenas para testes. Para uma versão de distribuição, configure uma chave de assinatura de lançamento de forma segura; não reutilize nem publique a chave de depuração.

## GitHub Actions

O workflow `.github/workflows/android-debug-apk.yml` executa testes unitários e tenta compilar o APK de depuração em pushes para `main`/`develop`, pull requests para `main` e manualmente pela aba **Actions**.

Quando a compilação terminar com sucesso, o APK será anexado como artefato `gamer-news-debug-apk` por 14 dias. Se a compilação falhar, consulte o log da execução; não haverá APK válido para baixar.

## Estrutura principal

```text
app/src/main/java/com/example/
  auth/          # Google, Steam e armazenamento seguro de contas
  community/     # modelos, catálogo, armazenamento local e moderação
  data/          # Room, modelos, APIs e repositório
  i18n/          # idiomas e contexto localizado
  notifications/ # notificações e sincronização
  support/       # LivePix e modelos de apoio
  ui/            # telas, componentes e tema
  viewmodel/     # estado e ações da aplicação
.github/workflows/
  android-debug-apk.yml
```

## Segurança e comunidade

Não colete senhas do Google ou Steam. Não exponha chaves privadas no cliente Android. Denúncias, moderação, limites de XP, cargos, permissões, presença e ranking precisam ser validados no servidor antes de serem considerados confiáveis.

## Licença

Adicione uma licença explícita antes de aceitar contribuições ou redistribuir o projeto. Até lá, não presuma que terceiros têm permissão para reutilizar o código.
