# Street Racing Mobile — protótipo 0.5 (pronto para APK)

Protótipo jogável em HTML5, pensado para tela vertical de celular.

## Testar
1. Extraia o ZIP.
2. Abra `www/index.html` em um navegador moderno.
3. Toque em JOGAR e segure o lado esquerdo/direito para desviar.
4. Colete moedas durante a corrida.
5. Na tela inicial, toque em GARAGEM para desbloquear e equipar pinturas.

## Garagem e preços
- Street Red: grátis.
- Ocean Blue: 150 moedas.
- Sunset Gold: 300 moedas.
- Midnight: 500 moedas.
- Royal Purple: 750 moedas.

Os preços aumentam gradualmente para exigir algumas corridas, sem deixar a progressão exageradamente longa. Moedas, recorde, pinturas desbloqueadas e carro selecionado ficam salvos no aparelho/navegador.

## Novidades da v0.5
- Missões diárias: 3 por dia (distância, moedas, "quase", power-ups ou corridas), com 3 níveis de dificuldade e recompensa de 40, 70 ou 110 moedas. Toque na missão concluída para resgatar. Renovam à meia-noite (horário do aparelho).
- Modos de jogo (toque na faixa "MODO" no menu): Dia, Noite (visão limitada com faróis) e Chuva (pista escorregadia). Noite e Chuva pagam moedas x1.5.
- Atributos por carro, visíveis na Garagem: Agilidade (direção), Velocidade (máxima) e Moedas (bônus).
  Red: equilibrado | Blue: ágil e mais lento | Gold: +25% moedas | Midnight: o mais rápido e pesado | Purple: melhor conjunto.

## Novidades da v0.4
- Pausa (botão ❚❚, tecla P/Esc; pausa sozinho ao sair do app) e botão de som.
- Power-ups na pista: Ímã (atrai moedas) e Escudo (absorve uma batida).
- Tela MELHORIAS: Ímã, Escudo e Valor da moeda (3 níveis: 200 / 450 / 800 moedas).
- Bônus "QUASE!" por passar rente ao trânsito, partículas, tremor de tela, vibração e efeitos sonoros.
- Trânsito mais justo (nunca bloqueia as 3 faixas) e cenário que muda a cada 500 m.
- Fim de jogo com moedas da corrida, aviso de novo recorde e botão MENU.
- Correções: Enter/Espaço não inicia mais o jogo na Garagem; toque acidental não reinicia na hora; multitoque nos controles; leitura segura do localStorage.
- Todos os dados salvos da v0.3 continuam valendo.

## Gerar o APK
### Opção A: na nuvem, sem instalar nada (GitHub Actions)
1. Crie um repositório no GitHub e envie todo o conteúdo desta pasta (inclusive `.github`).
2. Abra a aba Actions > "Build APK" > Run workflow (ou faça um push).
3. Ao terminar (uns 5 a 10 min), baixe `street-racing-mobile-apk` em Artifacts: dentro está o `app-debug.apk`.
4. Copie o APK para o celular e instale (permita "fontes desconhecidas").

### Opção B: no seu computador
Requisitos: Node 18+, JDK 17 e Android Studio (SDK).
  npm install
  npx cap add android
  npx cap sync android
  npx cap open android   (Build > Build APK) ou: cd android && ./gradlew assembleDebug

Obs.: o APK gerado é de teste (debug), instalável direto. Para publicar na Google Play é preciso um build assinado (release/AAB), ícone e splash próprios. Posso preparar essa etapa depois.
