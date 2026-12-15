# Portfólio — Bruno Reis Mendes

Portfólio acadêmico pessoal e profissional de Bruno Reis Mendes, estudante de Engenharia de Software na UniCatólica (2026.2), na disciplina Relações Princípios & Valores (RPV), com o Prof. Antônio Cesar. O site apresenta, em formato de lâminas navegáveis, a trajetória do aluno ao longo do semestre: apresentação, projeto de vida, valores, percurso cronológico, reflexões sobre ética e tecnologia, atividades avaliativas, a paródia apresentada em sala e as evidências fotográficas dos encontros.

🔗 **Site:** https://portfolio-bruno-rpv.vercel.app

## ✨ Funcionalidades / Seções

O portfólio é organizado em 10 lâminas (RPV.LOG 01–10), navegáveis pelo menu superior:

- **01 — Capa / Perfil:** apresentação do portfólio acadêmico, com a janela `student.profile` de Bruno Reis Mendes (Engenharia de Software, Prof. Antônio Cesar).
- **02 — Ponto de partida:** projeto de vida, valores, competências e habilidades (leitura, escrita e oratória).
- **03 — Percurso 2026:** linha do tempo cronológica dos encontros (12/08 a 02/12), com status de cada data e notas de contexto.
- **04 — Identidade & Escolhas:** integração, memória e persistência, com foto simbólica em família.
- **05 — Ética ≠ Moral:** reflexões do encontro de 09/09 sobre moral (normas sociais) e ética (reflexão crítica).
- **06 — Ética no Código:** alerta sobre responsabilidade técnica — prevenção de riscos, transparência, inclusão e privacidade.
- **07 — Atividade AVA (23/09):** quatro leituras avaliativas — Estudo, Acesso, Inclusão e Prevenção — com questão selecionada e comprovante de entrega.
- **08 — Encontro 04 (21/10):** trabalho em squad (seis pessoas, três perfis) para compor a paródia — ler, criar, falar e colaborar.
- **09 — Criatividade que ganha voz:** apresentação da paródia em 04/11 e critérios oficiais de avaliação detalhados em 18/11.
- **10 — Apêndice A:** letra integral da paródia, com filtros por tema (Vida Acadêmica, Argumentação, Autoria, Oralidade) e referência bibliográfica.

Interações presentes no site:

- Navegação direta pelas lâminas (01–10) e **Modo Slides** para apresentação.
- Linha do tempo clicável, com registro cronológico selecionado por data.
- Janelas em estilo retrô (`RetroWindow`) para perfil, notas de contexto e escolhas.
- Fotos dos encontros em molduras estilo polaroid, com ações de ampliar, trocar e remover imagens.

## 🏗️ Arquitetura

Aplicação de página única (SPA) em Vite + React 19 + TypeScript, sem roteamento por URL: as 10 lâminas são seções renderizadas a partir de um único componente principal.

- **`src/App.tsx`** concentra a aplicação (componentes internos `SlideShell`, `RetroWindow`, `PolaroidSlot` e `StarburstIcon`, além das interfaces `SlideInfo`, `TimelineNode`, `AvaQuestion`, `ParodyStanza` e `UploadedItem`) e o estado de navegação entre lâminas, modo slides, timeline selecionada, imagens das polaroids e filtro da paródia.
- **`src/data/content.ts`** guarda o conteúdo tipado do portfólio: metadados das lâminas (`slides`), linha do tempo (`timeline`), questões da atividade AVA (`avaQuestions`) e a letra da paródia (`parody`), separados da apresentação visual.
- **Estilização:** Tailwind CSS 4 importado em `src/index.css` (`@import "tailwindcss"`), com variáveis CSS próprias (`--ink`, `--paper`, `--amber`) e fonte Inter; ícones da biblioteca Lucide React.
- **Mídia:** imagens dos registros de aula ficam em `public/media/` e são servidas como arquivos estáticos.

## 🛠️ Tecnologias

| Tecnologia | Uso |
|---|---|
| React 19 | Interface e componentes |
| TypeScript | Tipagem do conteúdo e dos componentes |
| Vite | Build e servidor de desenvolvimento |
| Tailwind CSS 4 | Estilização utilitária |
| Lucide React | Ícones |
| Vercel | Deploy e hospedagem |

## 📁 Estrutura do projeto

```
public/
  media/            Imagens dos registros dos encontros
src/
  App.tsx           Aplicação principal (lâminas, navegação e interações)
  main.tsx          Ponto de entrada do React
  index.css         Tailwind CSS 4 e variáveis de tema
  vite-env.d.ts     Tipos do Vite
  data/
    content.ts      Conteúdo tipado (lâminas, timeline, AVA e paródia)
index.html          Página HTML inicial
vite.config.ts      Configuração do Vite
tsconfig.json       Configuração do TypeScript
package.json        Dependências e scripts
```

## 🚀 Como rodar localmente

Pré-requisitos: Node.js 18+.

```bash
git clone https://github.com/willyandouglaslima09-debug/portfolio-bruno-rpv.git
cd portfolio-bruno-rpv
npm install
npm run dev
```

Build de produção:

```bash
npm run build
```

## ☁️ Deploy

- **Site:** Vercel, publicado em https://portfolio-bruno-rpv.vercel.app

## 👤 Autor

Desenvolvido por Willian Douglas Pugas.
- GitHub: https://github.com/willyandouglaslima09-debug
- Portfólio: https://portfolio-wdp.vercel.app
