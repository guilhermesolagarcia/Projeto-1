# RETOMAR — onde paramos

Última sessão: **01/12/2026**. Projeto: **Dumont**, companhia aérea premium (portfólio, nível Mango).
Escopo e decisões: `docs/escopo.md`. Prompts e aprendizados de logo: `docs/prompts-logo.md`.

## Decidido

| | |
|---|---|
| Nome | **Dumont** (Santos Dumont; soa francês, é brasileiro) |
| Tipo | Premium |
| Slogan | **"A gente inventou isso."** (reservas: "Desde 1906.", "Tempo bem voado.", "Os Wright que nos perdoem.") |
| Rotas | Hub São Paulo (GRU), segunda casa Paris (CDG); 10 países; exceção doméstica: ponte Rio (aeroporto Santos Dumont) ↔ SP |
| Idiomas | PT-BR e EN |
| Cor | Degradê do rastro (cobalto → branco → laranja/vermelho, granulado) — **fora do logo**, entra depois |
| Código de voo | "DU 1906" |

## Em aberto
- **Logo** (fase atual) e **tipografia** (nasce junto com o logo)
- Classes de cabine (só para kit e menu, depois)

## Logo: o que já foi tentado

| Rodada | O quê | Resultado |
|---|---|---|
| 1 | 3 direções tipográficas (Belle Époque, Engenharia 1906, Monograma D) — `Pranchas/exploracao/direcoes-logo.html` | ❌ "sem ideia por trás" |
| 2 | 4 conceitos desenhados em código (14-Bis, chapéu+bigode, Torre-D, janela com rebites) — `conceitos-simbolo.html` | ❌ "parecem Canva" |
| 3 | Chapéu panamá: variações, IA, vetor, contexto — `logo-chapeu*.html`, `Pranchas/logo/*.svg`, `arte-ia/logo/chapeu-*` | ❌ Crítica do Impeccable 9/16: parado, fedora/Red Hat, não diz "voo". "Esquece o chapéu" |
| 4 | Ponteiro de relógio que é avião (IA) — `arte-ia/logo/ponteiro-r1-folha.png` | ❌ "ficou péssimo": leu como jato de clipart |

**Regras aprendidas:**
1. Padrão Mango: **um objeto chapado, uma cor, um detalhe que é a anatomia do próprio objeto** (caroço da manga). Legível em 16 px, desenhável de memória.
2. Sem degradê, sombra ou contorno no logo.
3. Nada de "letra + avião" ou ícone de avião genérico; a IA exagera o avião sempre que "airplane" está no prompt.
4. Fluxo que funcionou melhor: prompt → IA gera → escolher → **redesenhar em vetor** (curvas limpas).

## Próximo passo
Ideias ainda não testadas do Impeccable (detalhes em `docs/prompts-logo.md`, rodada 3):
- **IGUAL** (favorito): "=" feito de rastro duplo de jato, barras afinando e subindo; vira sistema "GRU = CDG". Prompt pronto. ⚠️ A história de que ele assinava "Santos=Dumont" **não foi confirmada**; conferir a assinatura no Wikimedia Commons antes de usar como narrativa.
- PERFIL (asa de fundo chato = D deitado), PRIMEIRO SALTO (linha que descola), DEMOISELLE (libélula, secundário), PÉ DIREITO (escada d'A Encantada, microtexto).

Ao retomar: gerar o **IGUAL** com o prompt pronto, ou decidir outro caminho.
