# Playbook Infinity Pass: sites com motion design

Registro de como o site da Infinity Pass foi feito, para virar processo repetível e serviço.

## 1. Briefing (o que pedir ao cliente)

- Logo em boa resolução (de preferência fundo preto e branco, ou SVG).
- Fotos e mockups que já existem (ex.: cartão de visita).
- Texto da empresa: o que faz, para quem, contatos, endereço, redes.
- 2 ou 3 sites de referência de que o cliente gosta.
- O que o site precisa fazer: só apresentar, captar contatos, vender, área do cliente.

## 2. Prompt que gerou este resultado

> Quero um site para a minha empresa [NOME], que faz [SERVIÇOS]. Use estas imagens da identidade
> visual e crie uma identidade a partir delas. Quero motion design: uma animação de scroll em que
> linhas se conectam formando um caminho pela página. Transforme o desenho do logo (não o cartão)
> em um modelo 3D que aparece no começo, no meio e no final da página (menor no final), animado
> pelo scroll. Informações: [ENDEREÇO], [E-MAIL], [REDES].

Pedido seguinte, que fez diferença:

> Faça também um teste de UX e UI para ver como vai ficar o visual e a experiência do usuário.

## 3. Passo a passo técnico

1. **Vetorizar o logo**: a imagem PNG é convertida em contornos com OpenCV
   (`findContours` + `approxPolyDP`), gerando um path SVG fiel ao original.
2. **Modelo 3D**: os contornos viram `THREE.Shape` e são extrudados com bisel
   (`ExtrudeGeometry`), com material metálico acetinado e um ambiente de estúdio (PMREM)
   para os reflexos. Biblioteca: Three.js r128 via cdnjs.
3. **Viagem do logo no scroll**: há três âncoras invisíveis na página (início, meio, fim).
   A cada quadro, a posição e o tamanho do logo são interpolados entre a âncora atual e a
   próxima, com giro completo na transição. Enquanto viaja, o logo encolhe e fica translúcido
   para não atrapalhar a leitura.
4. **Linha que se conecta**: elementos com `data-node` marcam os pontos. Um SVG liga os pontos
   com curvas que fazem a dobra no espaço vazio entre seções, e o `stroke-dashoffset` acompanha
   o scroll. Cada ponto acende quando a linha chega nele.
5. **Fallbacks**: sem WebGL, aparece o logo em SVG; com "reduzir movimento", as animações extras
   são desligadas.

## 4. Checklist de qualidade (rodar em todo site)

### UX/UI (automatizado com Playwright)
- [ ] Sem rolagem lateral em 360, 390, 768, 1024 e 1440 px
- [ ] Nenhum texto abaixo de 13 px; contraste WCAG AA
- [ ] Botões e links com 44 px ou mais de área de toque
- [ ] Navegação por teclado com foco visível e link "pular para o conteúdo"
- [ ] Links do menu levam à seção certa (abaixo do menu fixo)
- [ ] Formulário: validação, mensagens e estado de sucesso
- [ ] Sem erros de JavaScript no console
- [ ] Imagens com texto alternativo; títulos em ordem (H1, H2, H3)
- [ ] Fallback sem WebGL e modo de movimento reduzido

### Velocidade
- [ ] Lighthouse (Performance, Accessibility, Best Practices, SEO) acima de 90
- [ ] Imagens em JPG/WebP comprimidas; 3D com resolução limitada (1,5×)
- [ ] Teste em celular Android de entrada

### Segurança
- [ ] Cabeçalhos de segurança no `vercel.json`: Content-Security-Policy (liberando só cdnjs e
      Google Fonts), X-Content-Type-Options, Referrer-Policy, Permissions-Policy
- [ ] HTTPS sempre (a Vercel já faz)
- [ ] Formulário com proteção contra spam (honeypot ou captcha) quando tiver envio real
- [ ] Nenhuma chave ou senha no código do site
- [ ] Bibliotecas com versão fixa e atualizada

## 5. Próximos passos

- Montar templates por tipo de negócio (serviços, loja, restaurante, portfólio), cada um com
  uma ideia de animação própria.
- Ligar o formulário a um envio real (serviço de formulários ou WhatsApp).
- Aplicar os cabeçalhos de segurança e rodar o Lighthouse neste site.
- Depois dos sites: sistemas (painéis, automações com IA).
