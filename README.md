
# Alertas CAIXAS ↔ GERENTES (Expo + Firebase)

Projeto base minimalista para subir no Cursor e rodar no Expo com Firebase, Firestore, Functions e push (FCM).

## Passos rápidos
1) Crie um projeto no Firebase e habilite **Authentication → Anonymous**, **Firestore**, **Cloud Functions**, **Cloud Messaging**.
2) Em `src/firebase.ts`, cole as suas chaves de config do Firebase Web.
3) `npm i` na raiz e em `functions`.
4) `npx expo start` para rodar o app.
5) Faça `firebase login` e `firebase deploy --only functions` dentro de `functions` após configurar o projeto (ou use `npm run deploy` dentro de `functions`).

### Esquema de dados (Firestore)
- `groups/{groupId}`
- `groupDirectory/{code}`
- `groupSecrets/{groupId}` (somente Functions)
- `groupMembers/{groupId}/members/{uid}`
- `alerts/{groupId}/items/{alertId}`
- `users/{uid}/pushTokens/{token}`

As **Firestore Rules** estão no arquivo `firestore.rules`. Publique-as no console (ou via CLI).

## Telas
- **GroupScreen**: criar/entrar em grupo (código, senha, nome, equipe).
- **CaixasScreen**: botão para **Emitir Alerta**.
- **GerentesScreen**: recebe alerta, vibra/beeep contínuo até **Assumir e Encerrar** (ACK).

## Observações
- iOS: alerta contínuo somente enquanto o app estiver em **foreground** (limitações do iOS). Push abre a tela de GERENTES.
- Android: vibração+beep repetidos em foreground. Canal `alerts` configurado em `app.json`.
- Dados móveis: listener apenas em documentos essenciais, payloads curtos.
