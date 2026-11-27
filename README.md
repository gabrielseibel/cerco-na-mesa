# Cerco na Mesa

MVP de jogo em realidade aumentada para Android (Chrome + WebXR). Coloque um castelo em cima de uma mesa de verdade e esmague, com toques na tela, os soldadinhos que marcham até ele.

## Como jogar
1. Abra o link no Chrome de um Android compatível com ARCore (Google Play Services para AR instalado).
2. Toque em "Começar em AR", aponte para a mesa e mova o celular devagar.
3. Quando aparecer o círculo amarelo, toque para colocar o castelo.
4. Toque nos soldados: verdes valem 5, laranjas (rápidos) valem 10, azuis (com escudo, dois toques) valem 15.

**Mãos (teste):** escolha "Mãos" na tela inicial. No AR, faça uma pinça (polegar encostando no indicador) em cima do soldado para esmagar. Usa o acesso à câmera do WebXR (`camera-access`) e o MediaPipe Hand Landmarker; o toque continua valendo.

"Testar sem câmera" roda o jogo numa mesa virtual, em qualquer navegador.

## Publicar
Precisa de HTTPS. Suba `index.html` e `three.module.min.js` num repositório e ative o GitHub Pages (branch `main`, pasta raiz).
