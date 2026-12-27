# Softinsa Badges: aplicação móvel

Aplicação em Flutter para os consultores da Softinsa pedirem e acompanharem os seus badges de competências. Foi feita em grupo na unidade curricular de Programação para Dispositivos Móveis da Licenciatura em Engenharia Informática (UPV, Viseu).

O projeto tem três partes:

- [Aplicação web](https://github.com/GabrielCabral-dev/frontend-web)
- [API](https://github.com/GabrielCabral-dev/backend-softinsa)
- **Aplicação móvel** (este repositório)

## O que faz

- Catálogo de badges e candidatura com ficheiros de evidência
- Estado e histórico dos pedidos
- Badges obtidos, conquistas especiais e ranking de pontos
- Objetivos numa linha do tempo e estatísticas com gráficos
- Notificações push
- Dados guardados no telemóvel (SQLite) e sincronizados com a API quando há ligação

## Tecnologias

Flutter, Dart, Provider (estado), go_router (navegação), sqflite (SQLite), Firebase Messaging e fl_chart.

## Organização

```
lib/views/        ecrãs
lib/components/   partes usadas em vários ecrãs
lib/models/       dados da aplicação
lib/database/     base de dados local
lib/services/     API, sincronização, notificações e rotas
```

## Correr

O repositório não inclui as pastas `android` e `ios` nem a configuração do Firebase. É preciso criá-las primeiro:

```bash
flutter create .
flutterfire configure
flutter pub get
flutter run --dart-define=API_BASE_URL=https://endereco-da-api
```
