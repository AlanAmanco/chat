# Chat (Flutter)

App de chat em Flutter, **em andamento**. Projeto de estudos de 2024.
A parte de autenticação está pronta; a tela da conversa ainda é só um esqueleto.

## O que já funciona

- **Tela de login e cadastro** na mesma página, alternando entre "Entrar" e "Cadastrar".
- **Validação dos campos:** nome com pelo menos 5 caracteres, e-mail válido e senha com pelo menos 6.
- **Foto de perfil** escolhida da galeria (`image_picker`); sem foto, usa um avatar padrão.
- **Serviço de autenticação simulado** (`AuthMockService`): guarda os usuários na memória e avisa a tela por um `Stream`, que decide entre carregando, login ou chat.

## Organização (`lib/`)

- `pages/`: telas (carregando, login/cadastro, chat) e a que escolhe entre elas.
- `components/`: formulário de autenticação e seletor de foto.
- `core/models` e `core/services/auth`: dados do formulário, a interface `AuthService` e a versão simulada.

## Próximos passos

- Trocar o serviço simulado por um real (por exemplo, Firebase Authentication).
- Construir a tela de mensagens.

## Como rodar

```bash
flutter pub get
flutter run
```

Precisa do Flutter 3.16 ou mais novo (Dart 3.2.5 ou mais, como pede o `pubspec.yaml`).
