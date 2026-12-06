# GG Becho Android — projeto inicial

Este é um projeto Android nativo em Kotlin, preparado para abrir no Android Studio ou compilar na nuvem pelo GitHub Actions.

## Importante: o que realmente funciona nesta base
- Interface Android com tema escuro gamer.
- Criação e seleção de perfis independentes.
- Captura da próxima tecla física enquanto o app está aberto.
- Cadastro e remoção de mapeamentos por perfil.
- Preferências salvas localmente no celular.
- Serviço de Acessibilidade opcional que recebe teclas físicas configuradas, após ativação manual pelo usuário.
- Modo Gamer: uma tecla física configurada dispara um toque na posição percentual X/Y da tela por `dispatchGesture`.
- Modo Android: teclas configuradas podem acionar ações globais suportadas pelo Android (Voltar, Início, Recentes, Notificações e Configurações rápidas).
- Botão de desativação de emergência.

## Limitações importantes
- Esta é uma base de desenvolvimento 0.1.0, não um APK pronto. Não foi compilada nem testada em dispositivo real neste ambiente.
- A API pública do Android não permite remapear arbitrariamente qualquer tecla para outra tecla em todo o sistema sem privilégios especiais. O modo Android desta base oferece somente ações globais que a API de Acessibilidade expõe.
- O modo Gamer usa gestos de toque. A disponibilidade em jogos varia; jogos podem bloquear overlays/gestos ou exigir compatibilidade específica. Não há bypass de anti-cheat.
- O serviço de Acessibilidade precisa ser ativado manualmente em Configurações > Acessibilidade > GG Becho. O usuário controla essa permissão.
- O suporte de mouse externo (cliques, botões laterais, roda e movimento) ainda não está implementado nesta base.
- Não há macros, automação de gameplay, detecção de jogo, ajuste de sensibilidade ou exportação/importação nesta versão.
- O serviço só consome teclas cadastradas quando o usuário ativa o mapeamento. Não coleta texto de tela, senhas ou dados pessoais.
- O comportamento depende do fabricante, versão Android, teclado e jogo. Teste primeiro fora de jogos e desative o serviço se algo não funcionar como esperado.

## Requisitos de compilação
- Android Studio recente
- JDK 17
- Android SDK Platform 35
- Gradle 8.7+ (workflow usa Gradle 8.9)
- Android 8.0 (API 26) ou superior

## Compilar pelo GitHub usando somente o celular
1. Crie uma conta em https://github.com/ se ainda não tiver.
2. Crie um repositório novo e envie os arquivos deste projeto.
3. O workflow `.github/workflows/android.yml` compila o APK automaticamente.
4. Abra a aba Actions, selecione a execução mais recente e baixe o artefato `GG-Becho-debug-apk`.
5. Instale o APK no seu Android. Para instalação, o sistema pode pedir autorização para o navegador/gerenciador de arquivos instalar apps dessa fonte.
6. Depois, abra GG Becho e ative o serviço nas configurações de Acessibilidade.

Não instale APKs de fontes desconhecidas que não sejam o seu próprio artefato/repositório.
