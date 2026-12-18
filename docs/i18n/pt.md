# Gilbert Obfuscator

<div align="center">

<img src="../banner.svg" alt="Gilbert Obfuscator" width="100%" />

**Embaralhe uma imagem até ficar irreconhecível — e restaure-a localmente em um clique.**
Curva de preenchimento de Gilbert · arquivo HTML único · 1–100 passadas · decodificação automática · decodificação de captura · zero requisições de rede

[![License](https://img.shields.io/badge/license-MIT-FFC53D)](../../LICENSE)
[![Offline](https://img.shields.io/badge/offline-0%20requests-0E7C74)](../ALGORITHM.md)

**Idiomas:**
[简体中文](../../README.md) · [English](../../README.en.md) · [日本語](../../README.ja.md) · [한국어](../../README.ko.md) ·
[Deutsch](de.md) · [Français](fr.md) · [Español](es.md) · [Português](pt.md) · [Русский](ru.md) · [العربية](ar.md)

[Abrir o app](https://songyuanhong-nnn.github.io/Gilbert-Obfuscator/app.html) · [Site do projeto](https://songyuanhong-nnn.github.io/Gilbert-Obfuscator/) · [Manual (EN)](../USAGE.en.md) · [Algoritmo](../ALGORITHM.md)

</div>

---

## O que é

Uma ferramenta **de arquivo HTML único e 100% local** para ofuscar e restaurar imagens.

- Achata os pixels 2D em uma sequência 1D com uma **curva de preenchimento de Gilbert** e aplica um deslocamento fixo — a imagem parece destruída, mas é **reversível pixel a pixel**, sem senha e sem rede
- Ofuscar e restaurar são inversos exatos e podem ser empilhados **1–100 vezes**: ofuscar k vezes → restaurar k vezes → original idêntico byte a byte
- Mesmo algoritmo do [xiaofanqiehunxiao.com](https://xiaofanqiehunxiao.com/): mesmo tamanho e sem recompressão, os resultados são **idênticos byte a byte e decodificáveis entre si**
- **Decodificação automática**: classifica 201 candidatos (original + ofuscar 1–100 + restaurar 1–100) por nitidez e devolve o mais nítido
- **Decodificação de captura**: localiza o bloco ofuscado em uma captura (ignora faixas pretas, texto, botões), recorta nos pixels originais (sem redimensionar) e decodifica
- **Zero dependências, zero requisições de rede**: a ferramenta inteira é um único HTML

## Recursos

| Módulo | Capacidade |
|---|---|
| Modo automático | Cadeia 1 → 100 (ofuscar) e 1 → 100 (restaurar), 200 miniaturas; o passo inverso 100 restaura 100 % |
| Decodificação automática | 201 candidatos ordenados por nitidez (MAD) |
| Decodificação de captura | Detecta o bloco → recorta pixels originais (sem redimensionar) → 1–100 passadas → ajuste de bordas ±1/±2 px |
| Modo simples | Ofuscar N vezes / restaurar N vezes manualmente (N = 1–100) |
| Entrada | Arrastar e soltar, seletor de arquivo, Ctrl+V; PNG / JPG / WebP |
| Saída | PNG sem perda: quadro único, melhor resultado, bloco recortado, folha de 4 colunas |
| Privacidade | Um arquivo, zero dependências, CSP bloqueia toda conexão; a imagem nunca sai do computador |

## Início rápido

1. Abra <https://songyuanhong-nnn.github.io/Gilbert-Obfuscator/app.html> ou clone o repositório e dê dois cliques em `index.html` (sem servidor, sem build, sem internet).
2. Solte uma imagem (ou cole uma captura com Ctrl+V).
3. Escolha: **Modo automático** / **Decodificação automática** / **Decodificação de captura** / **Modo simples**.

> O padrão é «Original (sem redimensionar)»; só reduz se você escolher 512 / 768 / 1024.

## Algoritmo (idêntico ao xiaofanqiehunxiao.com)

```
u    = ordem de visita da curva de Gilbert (curva de Hilbert generalizada, comprimento N = W × H)
L    = round((√5 − 1) / 2 × N)          # passo da razão áurea ≈ 0,618 × N
ofuscar:   dst[u[(s + L) mod N]] ← src[u[s]]        , s = 0 … N−1
restaurar: dst[u[s]] ← src[u[(s + L) mod N]]        # deslocamento inverso
```

- Sem senha nem parâmetros; cada passada = um deslocamento de L na sequência da curva
- Inverso exato pixel a pixel: k ofuscas → k restaurações → idêntico byte a byte (verificado para k = 1…100)
- Nota: um bloco Gilbert é uma *imagem deslocada*, não ruído — as vizinhanças permanecem; por isso a nitidez usa MAD e a detecção usa verificação por decodificação

## Índice de nitidez (MAD)

- MAD = diferença absoluta média RGB entre pixels adjacentes (horizontal + vertical), 0–255
- Pontuação = 100 × (1 − MAD / 255)
- Blocos > 250 000 pixels usam amostragem com passo 2 (mesmo passo nos dois lados)
- A decodificação automática ordena os 201 candidatos por pontuação; diferença ≤ 0,01 é marcada como «empatados»

## Decodificação de captura

1. Cor de fundo = mediana por canal de amostras das quatro bordas
2. Máscara de primeiro plano = |Δr| + |Δg| + |Δb| > 36
3. Projeção de linhas segmentada a 0,35 × pico → projeção de colunas em cada faixa → retângulos candidatos (6 maiores + imagem inteira como reserva)
4. Cada candidato é **recortado nos pixels originais (sem redimensionar)** e testado com 1–100 passadas; o menor MAD vence
5. Sucesso: k ≥ 1, MAD ≤ 70 e ≤ 80 % do MAD anterior
6. Caso contrário, ajuste ±1/±2 px nas bordas do melhor candidato

## Compatibilidade e limites

| Caso | Resultado |
|---|---|
| Imagem ofuscada no tamanho original (PNG sem perda) | ✅ restauração 100 % |
| Saída do xiaofanqiehunxiao.com no mesmo tamanho | ✅ decodificação mútua (o site usa JPEG 0,95; leves desvios de cor possíveis) |
| Comprimida por WeChat / plataforma ou redimensionada (inclui capturas de visualização reduzida) | ❌ correspondência de pixels destruída, irreversível |
| Captura com faixas / texto / botões e bloco em 1:1 pixel | ✅ recorte + decodificação automáticos |
| Texto colado à imagem, fundo complexo | ⚠️ localização pode falhar (a interface explica) |
| Imagens muito grandes (sem redimensionamento por padrão) | ⚠️ funciona, mas é lento; escolha um limite 1024 se precisar |

## Privacidade e offline

- **Um arquivo, zero dependências**: sem CDN, sem fontes externas, sem análise
- CSP: `default-src 'none'; script-src 'unsafe-inline'; style-src 'unsafe-inline'; img-src data: blob:; connect-src 'none'`
- Auditoria: 0 referências http(s) externas; sem fetch / XHR / WebSocket / sendBeacon

## Autor e licença

**Made by Banana (宋沅鸿)** · GitHub: <https://github.com/Songyuanhong-nnn> · Site: <https://songyuanhong-nnn.github.io/Gilbert-Obfuscator/>

Licença MIT, veja [LICENSE](../../LICENSE).
