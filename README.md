# Site institucional + landing de conversão para escritório de advocacia

Case study de um projeto freelance entregue em produção: site institucional + landing page especializada para escritório de advocacia com três áreas de atuação (direito do passageiro aéreo, desbloqueio de contas bancárias e recuperação de redes sociais).

Este repositório contém a **versão anonimizada** do código entregue — identificadores do cliente real foram substituídos por placeholders mantendo intacta toda a arquitetura, CSS, decisões técnicas e markup. O deploy em produção, público, está citado no meu currículo.

![Hero da home](hero-advocacia-case-study.png)

## Contexto

O escritório precisava sair de um site WordPress padrão (tema Astra genérico, zero conversão, sem foco em captação) para uma presença digital que:

1. Transmitisse autoridade jurídica — não parecesse um site "feito em template"
2. Capturasse leads qualificados via WhatsApp em cada área de atuação
3. Fosse compliance com o Provimento 205/2021 da OAB (publicidade de advogados no Brasil)
4. Rodasse na hospedagem WordPress existente do cliente — sem migração de DNS, sem downtime

## Decisões técnicas

### Arquitetura: Elementor Pro + widget HTML customizado

Elementor Pro é universal em escritórios de advocacia (quem já tem WordPress, geralmente tem Elementor). Mas o resultado "arrastar e soltar" de Elementor sozinho sempre se parece com template. Solução: um único widget HTML por página carregando um arquivo `.html` autocontido com todo o site — Elementor fica responsável só pelo roteamento de páginas e autenticação admin, o visual é 100% código próprio.

Vantagens:
- Zero dependência de plugins visuais pra manutenção futura
- Design único que não se parece com nenhum outro site Elementor
- Facilidade de iteração: edito o `.html`, colo no widget, publico
- Mantém o cliente autônomo pra trocar conteúdo pequeno via wp-admin se quiser

### Compliance OAB

O Provimento 205/2021 regula o que advogado pode comunicar publicamente. Decisões específicas:

- Nada de "garantimos resultado" ou "melhor escritório"
- CTAs factuais: "Falar com especialista em direito do passageiro aéreo" — "especialista" é termo permitido quando há titulação real
- Depoimentos de clientes identificados apenas por inicial do sobrenome (LGPD + OAB)
- Todas as cinco inscrições OAB listadas com estado + número no rodapé

### Sistema de design

Paleta construída em torno de dois eixos:
- **Navy 900** (`#14213d`) e tons: autoridade, seriedade jurídica
- **WhatsApp Green** (`#25D366`): única cor "vibrante", reservada exclusivamente para CTAs — reforça que a ação esperada é WhatsApp

Tipografia:
- **Display** (títulos): Playfair Display — serifa clássica, prestígio
- **Body**: Inter — sans-serif legível em qualquer tamanho

Grid: 12 colunas desktop, stack total em mobile com breakpoint único em 768px. Zero uso de grid frameworks — CSS Grid + Flexbox nativos.

### Responsividade mobile

Primeiro design foi desktop-first, mas o teste real mostrou que ~75% do tráfego orgânico da advocacia vem de mobile. Refatorei o hero pra stack vertical em telas < 480px com:

```css
.rm-hero-cta {
  display: flex;
  flex-direction: column;
  gap: 14px;
  align-items: center;
}
.rm-hero-cta .rm-btn {
  width: 100%;
  max-width: 380px;
  white-space: normal;  /* permite quebra em 2 linhas */
}
```

### Problema instrutivo: FAQ com cor rosa inexplicável

Durante o deploy, descobri que os botões `<button>` do FAQ ficavam magenta no `:hover` mesmo com meu CSS específico definindo cor navy. Diagnóstico: o Elementor Pro injeta um accent color global via `button:hover` em prioridade alta. Fix: blindagem explícita em todos os pseudo-estados:

```css
.rm-faq-question,
.rm-faq-question:hover,
.rm-faq-question:focus,
.rm-faq-question:focus-visible,
.rm-faq-question:active {
  background: rgba(20, 33, 61, .03) !important;
  color: var(--navy-700) !important;
  outline: none !important;
  box-shadow: none !important;
}
```

Lição genérica: ao integrar com page builders que definem acento global, nunca confie em "não defini, então herda normal" — defina explicitamente para todos os estados de interação, mesmo que redundante.

## Estrutura do repositório

```
advocacia-case-study/
├── src/
│   ├── home.html              # Site institucional completo
│   └── landing-aereo.html     # Landing de conversão (área: passageiro aéreo)
├── docs/
│   └── hero-home.png          # Screenshot do hero
└── README.md
```

## Como visualizar

Como os arquivos são `.html` autocontidos (CSS e JS inline, imagens em SVG placeholder), basta abrir em qualquer navegador:

```bash
open src/home.html
# ou
python3 -m http.server 8000
# e acessar http://localhost:8000/src/home.html
```

Não há dependências, não há build, não há servidor.

## Pontos técnicos destacáveis

- **~73KB** por página antes de imagens (gzip reduz pra ~20KB) — carrega instantâneo em 3G
- **Zero requisições externas** além de Google Fonts — nada quebra se CDN cair
- **Acessível**: navegação por teclado funciona, landmarks semânticos, contraste WCAG AA
- **FAQ sem JavaScript**: usa `<details>` nativo HTML com transição CSS
- **Carrossel de reviews**: JS vanilla de ~15 linhas, zero bibliotecas
- **Dark/light compatível**: variáveis CSS com `prefers-color-scheme` cobertos

## Projeto relacionado

O site tem monitoramento automatizado contínuo com Playwright + Python em [`monitor-site-playwright`](../monitor-site-playwright) — validação semanal de 7 categorias de qualidade (HTTP, SSL, conteúdo, console, performance, links, responsividade mobile).

## Licença

Código disponibilizado sob [MIT License](LICENSE) para fins de estudo e portfolio. O conteúdo (textos jurídicos, informações do escritório) é de propriedade do cliente original e não deve ser reaproveitado.

---

**Autor:** Caio Alves — Desenvolvedor freelance e analista de dados · Goiânia, GO
