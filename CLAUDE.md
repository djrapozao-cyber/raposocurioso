# Raposo Curioso Viral — Regras do Projeto

## Identidade visual
- Cores: fundo `#080808`, laranja primário `#FF5722`, âmbar `#FFC107`, texto `#FAFAFA`
- Tipografia: `Space Grotesk` (títulos/nav/botões) + `Inter` (corpo)
- Tom: escuro, premium, animado — parecido com desmontandoomundo.com.br mas mais vibrante e responsivo
- Emoji do canal: 🦊 (nunca omitir da logo/nav)

## Assets disponíveis (usar sempre que relevante)
- `foto_perfil_previa_redonda.png` — foto de perfil do criador (seção Creator)
- `My_first_board_limpo/A-Pose/` — views do modelo 3D do Raposo (001–004)
- `My_first_board_limpo/Expressoes/` — expressões do personagem (001–006)
- `VIDEOS RAPOSO/*.mp4` — 27 vídeos 3D do canal, todos mudo e loop
- `PRINTS E INSITES/*.jpeg` — prints de resultados/insights do canal

## Vídeos recomendados por posição
- Hero: `raposo_como_funciona_f1.mp4`
- About visual: `raposo_motor_de_moto.mp4`
- CTA background: `raposo_h2r_x_panigale.mp4`
- Galeria: turbo, drift, h2r_compressor, grau, mt07, lampada, turbina, moto_v8

## Estrutura de seções (ordem obrigatória)
1. Loader → Nav → Hero (vídeo fullscreen)
2. Marquee animado
3. About (quem é o Raposo + stats)
4. Offer (3 cards: Skill / Kit Completo / Modelos 3D)
5. Gallery (scroll horizontal pinado — GSAP)
6. Social Proof (prints + números)
7. Comments (comentários do Instagram)
8. For / Not For (É pra você / Não é pra você)
9. Creator (foto + bio + redes)
10. FAQ (acordeão)
11. CTA final (vídeo background + botões de compra)
12. Footer

## Animações obrigatórias
- Lenis smooth scroll (`lerp: 0.08`)
- GSAP ScrollTrigger em: hero parallax, about parallax, gallery pin horizontal, CTA zoom
- IntersectionObserver para `.reveal`, `.reveal-left`, `.reveal-right`
- Count-up em todos os `[data-count]`
- Cursor customizado (dot + ring com lag)
- Progress bar no topo
- Marquee acelera com velocidade de scroll
- Split text nas linhas do hero title

## Regras de código
- Nunca remover `cursor: none` do body — o cursor customizado é parte do design
- Vídeos: sempre `autoplay muted loop playsinline` — nunca com áudio
- Imagens dos prints: `loading="lazy"` sempre
- Não usar `<iframe>` para vídeos externos — apenas os arquivos locais de `VIDEOS RAPOSO/`
- Manter `<body>` e `</html>` como última linha do arquivo
- Nunca duplicar `</body>` ou `</html>`

## Responsivo
- Mobile: nav colapsa em hamburger, gallery vira scroll livre (sem pin), grids viram 1 coluna
- Breakpoints: 1024px (tablet), 768px (mobile), 480px (small mobile)

## Preços atuais
- Skill personalizada: ~~R$ 47~~ → **R$ 19,90**
- Kit Completo Viral: ~~R$ 197~~ → **R$ 49,90** (curso completo + skill + modelos 3D + suporte personalizado)
- Modelos 3D: **incluso no Kit** (não vendido separadamente)

## Comentários do Instagram (reais — reel titan 150 / relação)
- **@marcosalves231**: "Qual recomendação para titan 150 2008 ks? Pra ela correr mais"
- **@raposocurioso_ofc** (resposta): explicação completa sobre relação 16x41, pinhão 17, perda de força na 5ª marcha
- **@marcosalves231** (reply): "🤜🤛 parabéns pela dica"
- **@luketa_yt**: "Aí coloca uma centralzinha e um Comadin 😍😍"
- **@mago.mn082**: "Coloca um kit 190+ comando relação 16/43 ou 15/38 😄😄"
- **@lucas_raridade_160**: "E o assunto é relação, eu domino viu. Ja testei td q se possa imagina em relação de 150/160."
- Para adicionar mais comentários: inserir `.comment-card` no grid da seção `#comments`

## Higgsfield MCP
- Está ativo na conta — usar apenas quando o usuário pedir novas imagens ou vídeos
- Gerar o mínimo necessário — apenas o que o layout realmente precisa
- Nunca gerar rostos reais de pessoas sem autorização
