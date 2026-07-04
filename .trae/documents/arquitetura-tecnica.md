## 1. Arquitetura do Projeto

Projeto de página única (SPA) totalmente estática, sem backend. Todo o conteúdo é renderizado no frontend com HTML, CSS e JavaScript puros.

```mermaid
flowchart TD
    A["HTML index.html"] --> B["CSS (Estilos)"]
    A --> C["JavaScript (Interatividade)"]
    B --> D["Animações CSS"]
    B --> E["Design Responsivo"]
    C --> F["Scroll Reveal"]
    C --> G["Custom Cursor"]
    C --> H["Partículas Flutuantes"]
    C --> I["Lightbox Galeria"]
```

## 2. Tecnologias

* **Frontend**: HTML5 + CSS3 + JavaScript (Vanilla) — sem frameworks ou bibliotecas externas

* **Fonte Externa**: Google Fonts ("Great Vibes" para títulos, "Lato" para corpo)

* **Inicialização**: Arquivo HTML único (`index.html`)

* **Backend**: Nenhum (site 100% estático)

* **Hospedagem**: GitHub Pages ou qualquer servidor estático

## 3. Estrutura de Arquivos

```
/
├── index.html          # Página principal (única)
└── .trae/documents/    # Documentos do projeto
    ├── PRD.md
    └── arquitetura-tecnica.md
```

## 4. APIs e Serviços Externos

* **Google Fonts**: carregamento das fontes "Great Vibes" e "Lato"

* **Nenhuma outra API externa** será utilizada

## 5. Estrutura do HTML (index.html)

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <!-- Meta tags, Google Fonts, Font Awesome (opcional) -->
  <!-- Estilos CSS inline -->
</head>
<body>
  <!-- Cursor personalizado (elemento que segue o mouse) -->
  
  <!-- Hero Section -->
  <!-- Nossa História Section -->
  <!-- Galeria de Momentos Section -->
  <!-- Mensagem de Aniversário Section -->
  <!-- Footer -->
  
  <!-- Scripts JavaScript -->
</body>
</html>
```

