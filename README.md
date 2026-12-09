# Infinity Pass

Site institucional da Infinity Pass: sistemas inteligentes com IA, consultoria de gestão financeira e empresarial, análise de dados e sites.

- Página estática (HTML, CSS e JS puros), sem etapa de build.
- Logo em 3D com Three.js r128 (via cdnjs), que acompanha o scroll do início ao contato.
- Linha contínua que se desenha com o scroll e conecta as seções.
- Fallback em SVG quando o navegador não tem WebGL; respeita "reduzir movimento".

## Arquivos

- `index.html`: o site
- `cartao.jpg`: mockup dos cartões
- `logo-infinity-pass.svg`: logo em vetor
- `teste-ux/`: relatório do teste de UX/UI com capturas

## Rodar localmente

```bash
python3 -m http.server 8000
```

## Deploy na Vercel

Importe o repositório na Vercel com o Framework Preset "Other" e sem comando de build. O diretório de saída é a raiz.
