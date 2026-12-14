# Pequenos Gigantes do Senhor

Site institucional da ONG **Pequenos Gigantes do Senhor** — projeto social em Jundiaí/SP que usa as artes marciais como ferramenta de educação em valores para jovens.

**Site no ar:** https://ong-pequenos-gigantesdo-senhor.vercel.app

## O que o site tem

- **Missão e história** — quem é a ONG e o que faz
- **Modalidades** — judô, muay thai e jiu-jitsu
- **Galeria** — carrossel de fotos de eventos e competições, com indicadores, navegação por teclado/botões e troca automática (pausa no hover e com `prefers-reduced-motion`)
- **Como ajudar** — doações de roupas, calçados e equipamentos, pontos de coleta e campanhas mensais
- **Contato** — endereço, responsável e telefone

## Como é feito

HTML, CSS e JavaScript puros, sem build nem dependência. `index.html` traz o conteúdo, `styles.css` (629 linhas) o layout responsivo e `script.js` o carrossel, que usa `transform: translateX` e `aria-selected` nos indicadores.

```bash
npx serve .     # serve local
```

Deploy estático na Vercel, a cada push na `main`.

## Estrutura

```
index.html
styles.css
script.js
img/            fotos de eventos e logo
```

> Site de projeto social. O contato e o endereço públicos são os divulgados pela própria ONG.
