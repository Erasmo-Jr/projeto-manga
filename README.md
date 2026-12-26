# Immunis — Projeto Mangá

Site oficial do mangá **Immunis**, criado por Erasmo, Raimundo (Rick) e Gabriele.

Um mundo que quase se destruiu de tanta liberdade. Uma Ordem que trocou o caos por uma prisão. E três piratas que acordaram — e não conseguem mais dormir.

## A história

As pessoas um dia acessaram as **Camadas** da existência — percepção, mente, liberdade, probabilidade e matéria. Sem maturidade, essa liberdade virou a **Guerra das Camadas**, e para o mundo não acabar foi criado o **Véu**. A **Ordem do Véu** controla a população pelo **Pulso**, uma vibração que se propaga por ferro, concreto e trilhos. O ponto fraco do sistema é o **mar**: longe das estruturas metálicas, o Pulso enfraquece e as pessoas despertam.

## A tripulação

- **Lira — Lady Onírica** (capitã): controle mental, telecinese e telepatia. Recompensa: ¥1.150.000.000
- **Endre — Punho de Aço**: move as peças, teletransporte e estratégia, braço mecânico de aço. Recompensa: ¥1.080.000.000
- **Rick — Nexus**: manipula as regras, com custo. Nasceu consciente. Recompensa: ¥1.020.000.000

## Estrutura do site

- `index.html` — apresentação do mangá e dos protagonistas
- `capitulos.html` — lista de capítulos
- `ler.html` — leitor de páginas (leitura da direita para a esquerda, como mangá japonês)
- `bibliografia.html` — bibliografias da Lira, do Rick e do Endre (Google Docs publicados embutidos)
- `base-universo.html` — base do mundo (Google Doc publicado embutido)
- `Imagens/` — artes dos personagens e páginas dos capítulos (`Imagens/capitulo-1/`)

Os documentos das bibliografias e da base do mundo são editados no Google Docs pelos autores; editar o documento reflete no site automaticamente.

## Como rodar localmente

```bash
python3 -m http.server 8000
```

Depois abra http://localhost:8000 no navegador.
