# EdScience-dev.github.io

![Portfólio — página inicial](screenshots/home.png)

Site de portfólio pessoal de Edelvan Chagas — físico e engenheiro, eletrônica de potência e tecnologia LED.

Publicado com GitHub Pages em **https://edscience-dev.github.io**

## Arquivos

| Arquivo | Conteúdo |
|---|---|
| `index.html` | Página única do portfólio (HTML/CSS, autocontido) |
| `cv/Edelvan-Chagas-CV-PT.pdf` | Currículo em português |
| `cv/Edelvan-Chagas-CV-EN.pdf` | Currículo em inglês |
| `img/` | Capturas de tela dos aplicativos exibidas no carrossel da seção Software (WebP) |
| `bancada/index.html` | Bancada de Estudos: site de referência com 142 tópicos de matemática, física e engenharia eletrônica |
| `favicon.svg`, `favicon.ico`, `img/apple-touch-icon.png` | Ícone EdScience da aba do navegador e da tela inicial |
| `img/og-card.png` | Imagem de prévia (1200 × 630) exibida quando o link é compartilhado |
| `.nojekyll` | Diz ao GitHub Pages para servir os arquivos como estão |

## Como publicar

Depois do primeiro push, no GitHub: **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: main / (root) → Save**. Em um ou dois minutos o site fica no ar no endereço acima.

## Editar

Altere o `index.html` localmente, abra no navegador para conferir e rode o `publicar_github.bat`. O site se atualiza sozinho em seguida.

## Contador de visitas (opcional)

O `index.html` já traz o gancho do [GoatCounter](https://www.goatcounter.com), que conta visitas sem cookies e sem dados pessoais. Para ativar, crie a conta gratuita no site, escolha o código (por exemplo `edscience`) e preencha a variável `GC` no último `<script>` do `index.html`. O contador só roda no endereço do GitHub Pages; cada aba do laboratório aberta também é registrada como evento.

## Laboratório interativo

Doze calculadoras com os modelos que uso nos projetos: dimensionamento de conversores, filtros e EMI, qualidade de energia, controle, perdas, tolerâncias, térmica, vida útil (LED e eletrolítico) e cor do LED. Todas abrem na aba **Lab** do site, e cada uma tem o botão **Copiar link**.


### Dimensionamento de conversores

![Dimensionamento de conversores](screenshots/lab/01-conv.png)

### Filtro LC

![Filtro LC](screenshots/lab/02-demo.png)

### EMI conduzida

![EMI conduzida](screenshots/lab/03-emi.png)

### THD e fator de potência

![THD e fator de potência](screenshots/lab/04-thd.png)

### Flicker

![Flicker](screenshots/lab/05-flicker.png)

### Malha de controle

![Malha de controle](screenshots/lab/06-malha.png)

### Perdas

![Perdas](screenshots/lab/07-perdas.png)

### Tolerâncias

![Tolerâncias](screenshots/lab/08-mc.png)

### Temperatura de junção

![Temperatura de junção](screenshots/lab/09-tj.png)

### Vida útil (TM-21)

![Vida útil (TM-21)](screenshots/lab/10-tm21.png)

### Vida do eletrolítico

![Vida do eletrolítico](screenshots/lab/11-ecap.png)

### Cor (SDCM)

![Cor (SDCM)](screenshots/lab/12-sdcm.png)

## Links do laboratório

Cada aba do laboratório interativo tem o botão **Copiar link**, que gera um endereço como `https://edscience-dev.github.io/#perdas?pTop=buck&pbO=6` e abre a aba já configurada.
