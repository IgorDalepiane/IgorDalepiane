# Assets para o deck

Ferramentas rápidas e conteúdo pronto para exportar/colar no template da Zallpy.

---

## 1. Timeline (Slide 3)

### Ferramentas sugeridas

| Ferramenta | Uso |
| --- | --- |
| Shapes nativos do PowerPoint / Google Slides | Mais rápido se já estiver no template |
| [Excalidraw](https://excalidraw.com) | Diagrama limpo → export PNG |
| [FigJam](https://www.figma.com/figjam/) | Mesmo fluxo |
| [Knight Lab Timeline](https://timeline.knightlab.com/) | Só se quiser interativo (não necessário) |

### Conteúdo da timeline (copiar)

```
ago/2021          Academy → entrada na Zallpy
2021–2025         Insel / BMW · fullstack · onboarding
~12 meses atrás   Senior I (iniciativa da empresa · sem MYC)
há 8 meses        ZDP · entregas de alto impacto
hoje              Make Your Case · 1º pedido formal
```

### Mermaid (exportar como imagem se quiser)

```mermaid
flowchart LR
  academy["ago/2021\nZallpy Academy"]
  insel["Insel / BMW\nFullstack"]
  senior["~12 meses\nSenior I"]
  zdp["8 meses\nZDP"]
  myc["Hoje\n1º MYC"]
  academy --> insel --> senior --> zdp --> myc
```

### Layout visual recomendado

- Linha horizontal com 4–5 nós
- Pouco texto por nó (máx. 2 linhas)
- Destacar **Senior I sem MYC** e **ZDP 8 meses** (são o gancho para o Faria)

Arquivo espelho: [`timeline.mmd`](timeline.mmd)

---

## 2. Kudos (Slide 9)

### Layout

- Grid **2×2** (ideal) ou **2×3** se incluir o 5º
- Prints recortados, fundo branco, sombra leve do próprio card
- Não colocar texto extra por cima dos prints

### Ordem de prioridade (usar nesta ordem)

| # | Mensagem (resumo) | Por que entra |
| --- | --- | --- |
| 1 | Kudos bugs EduTech / “resolvemos o problema da imagem” | Prova de impacto em produção |
| 2 | Atividades recentes (“tu é o cara” / bugs) | Entrega recente + reconhecimento do time |
| 3 | Qualidade técnica e capricho em cada entrega | Padrão de trabalho |
| 4 | IA + Cursor para o time | Influência / processo (liga ao slide 8) |
| 5 | *(opcional)* 1º mês na ZDP já entregou | Onboarding rápido |

### Fala (15–20s)

“No ZDP, em poucos meses, o reconhecimento veio atrelado a entregas concretas — produção, qualidade e também iniciativas de processo como IA e padrões de teste.”

---

## 3. Cards do Feedback 360 (Slides 10–11)

### Slide 10 — síntese visual

Cinco chips/cards lado a lado (ou 2 linhas):

```
Resultados          →  Excede um pouco
Comportamento       →  Excede um pouco
Técnico             →  Excede um pouco / Excede muito
Influência          →  Excede um pouco / Excede muito
Colaboração         →  Excede um pouco
```

Rodapé pequeno: `6 respostas · Insel (BMW)`

### Slide 11 — citações (cards com aspas)

Usar **4 cards**. Texto já enxuto para o slide:

**Card A — Entregas**  
“Bastante eficiente e detalhista, sempre no prazo.”

**Card B — Comportamento**  
“Mediador em discussões… cobriu reuniões e responsabilidades de SM.”

**Card C — Influência**  
“Maior responsável pelo onboarding dos últimos membros do time.” *(Excede muito)*

**Card D — Técnico**  
“Competente em todas as stacks… código legível e claro.” *(Excede muito)*

**Faixa inferior (opcional, 1 linha):**  
Oportunidade: urgência de fechar a sprint por completo · mais KTs/Dojos

### Ferramentas

- Cards nativos do PowerPoint (retângulos + aspas)
- Ou Excalidraw com 4 cards → PNG único

---

## 4. Mapa de impacto ZDP (opcional)

Só use se quiser **um** slide-resumo **antes** dos slides 4–7. Caso contrário, pule — os 4 slides separados ficam mais claros na fala.

```mermaid
flowchart TB
  prod["Produção\nWorkers / certificados\nPods estáveis"]
  produto["Produto\nQuizzes e progresso\nSequencialidade"]
  qualidade["Qualidade\ndata-testids\nMenos retrabalho QA"]
  plataforma["Plataforma ZIP\nLib de jobs\n7 jobs · -5200 linhas"]
  prod --- produto
  produto --- qualidade
  qualidade --- plataforma
```

Ferramenta: Excalidraw / Miro → export PNG.

---

## Checklist de montagem

1. [ ] Criar 13 slides vazios no template Zallpy com os títulos de `slides.md`
2. [ ] Colar bullets (enxugar se o template apertar)
3. [ ] Inserir timeline no slide 3
4. [ ] Inserir colagem de kudos no slide 9
5. [ ] Montar chips + 4 cards do 360 (slides 10–11)
6. [ ] Conferir números do pedido no slide 12
7. [ ] Ensaiar com `roteiro-fala.md` (8–12 min)
