# NODULO — Editor de vídeo online grátis, direto no navegador

**[▶ Abrir o editor](https://nodulo.js.org/)**

NODULO é um editor de vídeo completo escrito **100% em JavaScript puro**, em um único arquivo HTML, sem build e sem dependências instaladas. Roda no navegador do celular, offline, e salva os projetos localmente.

## Como foi feito (JavaScript)

- **Canvas 2D** para toda a composição de vídeo, camadas, filtros e máscaras
- **Three.js** (via ESM import map) para o 3D real: cubo, esfera, extrusão, GLB e câmera com órbita
- **WebCodecs API** (`VideoEncoder` / `VideoFrame`) para exportação MP4 quadro a quadro
- **MediaRecorder** para exportação em tempo real com áudio
- **Web Audio API** para mixagem, formas de onda e detecção de batidas
- **IndexedDB** para salvar projetos e mídias no aparelho
- **Service Worker** para funcionar offline (PWA instalável)
- Zero framework, zero bundler: um `index.html` de ~500 KB

## Recursos

- Linha do tempo com camadas, cortes, keyframes e curvas de easing por propriedade
- 50 efeitos 3D prontos e câmera 3D de cena com paralaxe real
- Chroma key, máscaras de recorte, motion blur, distorções e curvas de cor
- Narração por microfone, importação de modelos `.glb`
- Exportação em 720p, 1080p e 4K

## Rodar localmente

Baixe o `index.html` e abra no navegador. É só isso — não precisa de servidor nem de `npm install`.

---

Feito por Noah David Harari.
