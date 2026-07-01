## 1. Visão Geral do Produto

Site-presente para celebrar o aniversário do namorado e o primeiro ano de relacionamento do casal. Uma página única e romântica que conta a história do casal, exibe fotos dos momentos especiais e transmite uma mensagem de amor.

- Público-alvo: o namorado da autora (presenteado) e a própria autora
- Valor emocional: presente personalizado e memorável que celebra duas datas especiais simultaneamente

## 2. Funcionalidades Principais

### 2.1 Módulos da Página Única

1. **Hero / Cabeçalho**: Nomes do casal, tempo juntos, data comemorativa com animação de entrada
2. **Nossa História**: Linha do tempo ou texto emocionante sobre o relacionamento
3. **Galeria de Momentos**: Fotos do casal com efeito de luz de fundo e hover
4. **Mensagem de Aniversário**: Carta ou mensagem especial em destaque
5. **Contagem Regressiva/Progressiva**: Tempo decorrido desde o início do relacionamento

### 2.2 Detalhamento da Página

| Nome do Módulo | Descrição |
|----------------|-----------|
| Hero | Título com nomes, data comemorativa, corações flutuando ao fundo |
| Nossa História | Texto narrativo com detalhes da história do casal |
| Galeria | Grid de fotos com efeito lightbox ao clicar |
| Mensagem | Carta de aniversário com efeito de revelação |
| Footer | Créditos e declaração final |

## 3. Fluxo Principal

O usuário abre a página e é recebido por uma animação de entrada. Conforme rola a página, cada seção é revelada com animações suaves. O cursor personalizado em formato de coração acompanha o mouse. Ao final, uma mensagem especial é exibida.

```mermaid
flowchart TD
    A["Abrir página"] --> B["Animação de entrada no Hero"]
    B --> C["Rolar para Nossa História"]
    C --> D["Revelar Galeria de Fotos"]
    D --> E["Exibir Mensagem de Aniversário"]
    E --> F["Footer com declaração final"]
```

## 4. Design de Interface

### 4.1 Estilo Visual

- **Paleta de Cores**:
  - Vermelho principal: `#D32F2F` (paixão, amor)
  - Laranja quente: `#FF6D00` (energia, aconchego)
  - Rosa detalhes: `#F48FB1`, `#FCE4EC` (romantismo, carinho)
  - Fundo: gradiente suave entre `#FFF5F5` e `#FFF8E1`
  - Texto: `#3E2723` (marrom escuro) e `#FFFFFF` (branco)

- **Tipografia**:
  - Título/fonte decorativa: "Great Vibes" (cursiva elegante) ou "Playfair Display"
  - Corpo: "Lato" ou "Raleway" (leve e moderna)

- **Botões/Elementos**: Bordas arredondadas, sombras suaves, gradientes

- **Layout**: Centralizado, rolagem vertical suave com animações de entrada (scroll reveal)

- **Cursor**: Customizado em formato de coração usando SVG ou emoji ♥ redimensionado

### 4.2 Design da Página

| Módulo | Elementos de UI |
|--------|-----------------|
| Hero | Fundo gradiente vermelho-laranja, nomes em fonte cursiva decorativa, corações flutuando, partículas douradas/laranja |
| Nossa História | Texto com fade-in ao scroll, linha do tempo decorativa com marcadores em coração |
| Galeria | Grid responsivo 2-3 colunas, fotos com borda sutil, hover com brilho e escala, lightbox ao clicar |
| Mensagem | Card estilizado com borda decorativa, ícone de presente, mensagem com revelação tipo carta |
| Footer | Texto centralizado, gradiente sutil |

### 4.3 Responsividade

- Abordagem: **desktop-first** com adaptação mobile
- Mobile: layout em coluna única, fotos em grid de 1 coluna, fontes ajustadas
- Touch: botões e links com área de toque ampliada
- Breakpoints: 1024px (tablet), 768px (mobile)

## 5. Experiências Especiais

- **Cursor coração**: cursor customizado que segue o mouse, muda de cor ou tamanho em elementos interativos
- **Partículas flutuantes**: corações e brilhos no fundo do Hero
- **Revelação ao scroll**: cada seção aparece com animação suave ao rolar
- **Efeito acordeão/música**: possibilidade de tocar uma música romântica ao carregar (opcional)
