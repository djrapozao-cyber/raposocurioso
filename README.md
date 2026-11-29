# 🦊 Raposo Curioso Viral

Premium landing page for educational 3D video content — learn to create viral videos using AI, Three.js, and professional production techniques.

## 📋 O que é?

Skill personalizada + Curso completo + Modelos 3D + Suporte direto para replicar os vídeos do Raposo Curioso.

**Website:** https://github.com/djrapozao-cyber/raposo-curioso-viral

## 💰 Preços

- **Skill Personalizada** — R$ 19,90 (acesso vitalício)
- **Kit Completo Viral** — R$ 49,90 (acesso vitalício)
  - Curso completo passo a passo
  - Skill personalizada inclusa
  - Modelos 3D prontos para usar
  - Suporte personalizado direto
  - Atualizações vitalícias

## 🎯 O que você recebe no Kit Completo

- ✅ Curso completo para replicar os vídeos
- ✅ Skill de IA personalizada (integrada ao Claude Code)
- ✅ 40+ modelos 3D prontos (formato .glb / .gltf)
- ✅ Sistema de produção passo a passo
- ✅ Suporte personalizado na comunidade
- ✅ Atualizações de modelos e conteúdo vitalícios

## 🚀 Tecnologia

- HTML5 / CSS3 / Vanilla JavaScript
- **GSAP 3.12.5** — ScrollTrigger para animações scroll-driven
- **Lenis 1.0.42** — Smooth scroll behavior
- **Three.js** — Renderização 3D (nos vídeos do canal)
- **IntersectionObserver** — Lazy loading de vídeos e scroll reveals
- Responsivo para mobile, tablet e desktop
- Dark theme premium com laranja (#FF5722)

## 📁 Estrutura do Projeto

```
raposo-curioso-viral/
├── index.html                    # Landing page principal
├── gerar-thumbs.html            # Gerador de thumbnails para vídeos
├── CLAUDE.md                    # Documentação do projeto
├── README.md                    # Este arquivo
├── .gitignore                   # Arquivos ignorados no Git
│
├── VIDEOS RAPOSO/               # 27 vídeos 3D do canal (mudo, loop)
│   ├── raposo_turbo.mp4
│   ├── raposo_drift.mp4
│   ├── raposo_h2r_compressor.mp4
│   ├── raposo_grau.mp4
│   ├── raposo_mt07.mp4
│   ├── raposo_lampada.mp4
│   ├── raposo_turbina.mp4
│   ├── raposo_moto_v8.mp4
│   ├── raposo_como_funciona_f1.mp4
│   ├── raposo_coroa_pinhao.mp4
│   ├── raposo_h2r_x_panigale.mp4
│   ├── raposo_miolo_escape.mp4
│   ├── raposo_rua_x_motogp.mp4
│   ├── raposo_xj6_turbo.mp4
│   ├── raposo_motor_de_moto.mp4
│   └── raposo_cg160_turbo_v3.mp4
│
├── THUMBS/                      # Thumbnails dos vídeos (posters)
│   ├── raposo_turbo.jpg
│   ├── raposo_drift.jpg
│   ├── raposo_h2r_compressor.jpg
│   ├── raposo_grau.jpg
│   ├── raposo_mt07.jpg
│   ├── raposo_lampada.jpg
│   ├── raposo_turbina.jpg
│   ├── raposo_moto_v8.jpg
│   ├── raposo_como_funciona_f1.jpg
│   ├── raposo_coroa_pinhao.jpg
│   ├── raposo_h2r_x_panigale.jpg
│   ├── raposo_miolo_escape.jpg
│   ├── raposo_rua_x_motogp.jpg
│   ├── raposo_xj6_turbo.jpg
│   ├── raposo_motor_de_moto.jpg
│   └── raposo_cg160_turbo_v3.jpg
│
├── PRINTS E INSITES/            # Screenshots de resultados
│   └── *.jpeg
│
├── My_first_board_limpo/        # Modelos 3D do personagem Raposo
│   ├── A-Pose/
│   │   ├── 001_Frente.jpg
│   │   ├── 002_Perfil.jpg
│   │   ├── 003_Costas.jpg
│   │   └── 004_TresQuartos.jpg
│   └── Expressoes/
│       ├── 001_Neutro.jpg
│       ├── 002_Sorrisao.jpg
│       └── ...
│
└── foto_perfil_previa_redonda.png  # Foto do criador
```

## 🎨 Design & Animations

- Custom cursor com lag effect
- Progress bar de scroll no topo
- Hero parallax scrolling
- Video gallery marquee duplo (forward/reverse)
- Testimonial carousel
- Scroll reveals com IntersectionObserver
- Count-up animations em estatísticas
- Smooth scroll via Lenis
- Responsive breakpoints: 1024px, 768px, 480px

## 📱 Sections

1. **Loader** — Animação de carregamento (fox 🦊 + progress bar)
2. **Navigation** — Fixed nav com scroll effects + mobile hamburger
3. **Hero** — Full-screen video background com CTA
4. **Marquee** — Features carousel animado
5. **About** — O Raposo + estatísticas
6. **Offer** — 3 pricing cards (Skill / Kit Completo / Modelos 3D)
7. **Gallery** — Dual-row video marquee (14 vídeos × 2 seamless)
8. **Social Proof** — Prints de resultados + números
9. **Comments** — Comentários reais do Instagram em marquee + featured grid
10. **For/Not For** — Checklist de quem é o público
11. **Creator** — Bio do Raposo + redes sociais
12. **FAQ** — Accordeão com 6 perguntas
13. **CTA** — Call-to-action final com video background
14. **Footer** — Links + copyright

## 🔗 Links Sociais

- 📸 Instagram: https://www.instagram.com/raposocurioso_ofc/reels
- ▶️ YouTube: https://www.youtube.com/@raposocurioso_ofc
- 🎵 TikTok: https://www.tiktok.com/@raposocurioso_ofc

## 📝 Como usar

1. Clone o repositório
2. Abra `index.html` em um navegador moderno
3. Certifique-se de que as pastas `VIDEOS RAPOSO/`, `THUMBS/`, `PRINTS E INSITES/` estão no mesmo diretório
4. Os vídeos vão fazer autoplay com posters (thumbnails) visíveis antes de carregar

## 🎯 Performance

- Vídeos com IntersectionObserver para lazy-load e autoplay seletivo
- Thumbnails como posters para feedback visual imediato
- CSS animations otimizadas
- Smooth scroll com Lenis (lerp: 0.08)
- GSAP ScrollTrigger para efeitos GPU-acelerados

## 🛠️ Dependências Externas

- **GSAP** (CDN): Scroll animations
- **ScrollTrigger** (GSAP plugin): Scroll-driven effects
- **SplitText** (GSAP plugin): Text animations
- **Lenis** (CDN): Smooth scrolling
- **Google Fonts**: Space Grotesk + Inter

Tudo carregado via CDN — zero build tools necessários.

## 📄 Licença

Proprietary — Raposo Curioso Viral. Todos os direitos reservados.

---

**Feito com** ♥ **e muito 3D** 🦊

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
