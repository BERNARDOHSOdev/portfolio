# Retrato

Original preservado: `src-assets/bernardo-original.png` (ex-`dist/assets/bernardo.png`).
Versão editada (fundo removido): `src-assets/bernardo-hero-novo.png`.

Editado com a ferramenta integrada ImageGen para extrair o fundo preto e produzir transparência real. Prompt: preservar identidade facial, expressão, textura da pele, cabelo, brincos, roupa preta, pose, celular e mão; remover apenas o fundo; manter dedos e roupa opacos; evitar halos, borrões, degradês e alterações faciais.

## Uso no site

O site não usa os PNG diretamente. Em `dist/assets` ficam os WebP gerados a partir deles:

- `bernardo-hero-novo-540.webp`, `bernardo-hero-novo-760.webp` e `bernardo-hero-novo-1086.webp` — hero responsivo (`srcset` em `index.html`).
- `og-image.jpg` — card de Open Graph (1200×630) composto a partir do retrato.

## Regenerar

Os originais usados ficam em `src-assets/`. Para recriar os WebP, o script de conversão usa o pacote `sharp` (Node.js) com qualidade 80.

## iPhone preto (2026-12-10)

O hero atual usa `bernardo-hero-hq-*.webp`. O original sem edição ficou em `src-assets/bernardo-hero-hq-original.png`
(extraído do WebP de 1600 px) e também no backup `_backup-2026-12-10-redesign/antes-lote-2026-12-10/`.
A versão com o celular recolorido para preto é `src-assets/bernardo-hero-hq-iphone-preto.png`: máscara traçada à mão
em torno dos dedos + refinamento por cor nas bordas; só o corpo, a moldura e o módulo da câmera foram escurecidos
(reflexos preservados pela luminância original); lentes, mão e dedos intactos. Os quatro WebP foram regerados a partir dela.

## Correção dos dedos (2026-12-20)

A máscara do celular preto tinha avançado 2 a 4 px sobre a borda dos dedos (sobretudo a borda de cima do dedo médio e a base
do indicador), deixando o dedo com contorno "mordido". A máscara foi refeita nessa faixa com GrabCut sobre o original,
semeado pela máscara antiga, com contorno suavizado e borda de ~1 px; o escurecimento usa o mesmo modelo da edição anterior
(luminância original × tom frio). O resto do celular ficou idêntico. WebP regerados (qualidade 86) e cache do `srcset` em `?v=3`.

## Retoque da mão (2026-12-20)

A foto base (ampliada por IA) tinha os dedos médio, anelar e mínimo deformados. Retoque manual em `bernardo-hero-hq-iphone-preto.png`:
pontas do médio e do anelar menos caídas (liquify leve), mínimo afinado e com a ponta encurtada, "espinho" de pele entre o
anelar e o mínimo removido, contornos de cima do médio e do anelar refeitos com curva suave, botões da lateral esquerda
limpos e uma moldura grafite discreta em volta do celular para ele não sumir contra a camisa preta.
Depois, as pontas do médio e do anelar (que dobravam em "gancho" com vinco e duas bolotas) foram redesenhadas como
pontas retas e arredondadas, usando a textura do próprio dedo. WebP em `?v=6`.
