# Sonic The Hedgehog 2 — Emerald Edition

Fangame 2D de 16 bits que roda direto no navegador (um único arquivo HTML, sem instalar nada).
Estilo Sonic 2 com fase Emerald Hill, seleção de fase estilo Sonic 3, física 360 (ladeiras, rolamento e loops),
três personagens e **finais secretos**.

## Jogar
- **Computador:** abra `index.html` no navegador (ou o link do GitHub Pages).
- **Celular:** abra `mobile.html` (tem direcional e botões na tela) ou instale o APK (veja abaixo).

## Controles
| Ação | Teclado | Celular |
|---|---|---|
| Andar | Setas ← → | Direcional |
| Rolar | Seta ↓ correndo | Direcional ↓ |
| Pular | Z | Botão redondo (PULO) |
| Confirmar | Enter | START |
| Voltar | Esc | Ícone de pause |
| Apagar a data (no menu) | Segurar F | Botão F: APAGAR |

## APK (Android)
O APK é gerado automaticamente pelo GitHub:
1. Aba **Actions** → **Gerar APK** → abra a execução mais recente.
2. Baixe o arquivo em **Artifacts** (`Sonic2-EmeraldEdition-apk`), descompacte e instale no celular
   (precisa permitir "instalar apps de fontes desconhecidas").

Para publicar numa **Release**: crie uma tag `v1.0` — o APK é anexado sozinho.

## Estrutura
- `index.html` — versão computador
- `mobile.html` — versão celular (controles na tela)
- `android/` — projeto Android (WebView) que embute `mobile.html`
- `sprites_recortados/` — sprites recortados das sheets (controles e big ring)
- `.github/workflows/` — publicação no Pages e geração do APK

## Observações
- A fonte *Press Start 2P* vem do Google Fonts; sem internet o jogo usa uma fonte padrão e o texto fica um pouco diferente.

## Avisos e créditos
Projeto de fã, **não oficial** e sem fins lucrativos. Sonic the Hedgehog e personagens são marcas da **SEGA / Sonic Team**.
Sprites originais e músicas dos jogos da SEGA, usados sem fins comerciais.
Sprites de anéis/special rings: The Spriters Resource (rip de Sonic 3). Sprites dos controles de toque: ripados por **Jammin**.
Se algum detentor dos direitos pedir, o conteúdo será removido.
