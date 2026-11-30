# citysimulator

# Prefeito da Cidade

## 1. Firebase (console.firebase.google.com)
1. Crie um projeto (plano gratuito Spark).
2. Em Authentication > Método de login, ative **Google**.
3. Em Firestore Database, crie o banco em modo de produção.
4. Na aba **Regras** do Firestore, cole as regras abaixo e publique.
5. Em Configurações do projeto, adicione um app **Web** e copie os dados para `config.js`.

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /usuarios/{uid}/{documento=**} {
      allow read, write: if request.auth != null && request.auth.uid == uid;
    }
  }
}
```

## 2. GitHub Pages
1. Crie um repositório e envie `index.html`, `config.js` e este arquivo.
2. Settings > Pages > Deploy from a branch > `main` / `(root)`.
3. Anote o endereço: `https://SEU-USUARIO.github.io/NOME-DO-REPOSITORIO/`.

## 3. Liberar o endereço
No Firebase: Authentication > Configurações > Domínios autorizados > adicione `SEU-USUARIO.github.io`.

## Observações
- Os dados de `config.js` identificam o projeto e podem ficar públicos; quem protege o progresso são as regras acima.
- Nunca envie ao GitHub chaves de conta de serviço (arquivos JSON de administrador).
- Mapa: © colaboradores do OpenStreetMap.
