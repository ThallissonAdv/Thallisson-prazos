# Painel de Prazos

Painel de prazos processuais (PWA) com login Google e dados em tempo real no Firebase Firestore, publicado pelo GitHub Pages a partir da pasta `docs/`.

## Privacidade
Este repositório é público, mas **não contém nenhum dado**: nada de números de processo, partes, prazos ou andamentos. Tudo isso fica apenas no Firestore, e as regras do banco (`firestore.rules`, configuradas no Console do Firebase) só liberam leitura e gravação para a conta autorizada. Sem esse login, o site mostra apenas a tela de entrada.

Os identificadores do `firebaseConfig` no `index.html` são públicos por natureza: identificam o projeto, mas não dão acesso aos dados.

## Instalar como app
Abra o site no celular e use **Adicionar à tela inicial** (Android/Chrome oferece **Instalar app**). No computador, o Chrome/Edge mostra o ícone de instalar na barra de endereço.

## Publicação
Settings → Pages → *Deploy from a branch* → `main` / `docs`. Cada alteração na `main` é publicada em cerca de 1 minuto.
