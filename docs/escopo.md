# Escopo — companhia aérea

Projeto novo, no mesmo nível da Mango. Cada pasta de referência vira uma parte do projeto.

## 1. Fundação (vem antes de tudo, o resto depende disso)

| Parte | O que decide |
|---|---|
| **Tipo de companhia** | **Decidido (30/11/2026): premium.** O nome Dumont pede elegância |
| **Nome** | **Decidido (30/11/2026): Dumont.** Homenagem a Santos Dumont; soa francês (casa com a paleta base França) e é brasileiro. Código de voo ideia: "DU 1906" (ano do 14-Bis). Conflitos checados: só a extinta Viação Aérea Santos Dumont (1944–1952, Rio) e a Dumont Aviation Group (fretamento executivo nos EUA, não companhia aérea). Evitar "Dumont Jets" |
| **Posicionamento** | Por que a companhia existe, o que faz diferente. Dele saem o tom de voz, o slogan, o menu e o kit (na Mango foi "Nossa cor são todas"). **Slogan decidido (30/11/2026): "A gente inventou isso."** Orgulho com humor: puxa a briga Santos Dumont × irmãos Wright. "Mágico" foi rejeitado por ser clichê. Ideias guardadas: "Desde 1906.", "Tempo bem voado.", "Os Wright que nos perdoem.", microtextos ("Abastecendo o 14-Bis…", "Esse voo não decolou.") |
| **Rotas e hub** | De onde sai e para onde voa. É o "catálogo": o planejar viagem só mostra destinos que existem aqui. **Decidido (30/11/2026):** hub São Paulo (GRU), segunda casa Paris (CDG): Brasil → Paris → mundo, como o próprio Dumont. 10 destinos, travados de propósito: França (Paris, direto), Japão (Tóquio, via Paris), China (Xangai, via Paris), Noruega (Oslo/Tromsø, via Paris), Portugal (Lisboa, direto), EUA (Nova York, direto), Itália (Roma, via Paris), Grécia (Santorini, via Paris), Islândia (Reykjavik, via Paris), África do Sul (Cidade do Cabo, direto). Doméstico: só internacional, com **uma exceção, a ponte Rio (aeroporto Santos Dumont) ↔ São Paulo** |
| **Idiomas** | **Decidido (30/11/2026): site em PT-BR e EN.** O nome gigante do destino troca junto (JAPÃO / JAPAN) |
| **Classes de cabine** | Quais classes e com que nomes. Kit e menu mudam por classe |
| **Tipografia** | Cor já decidida, fonte ainda não. Vive no ticket, na placa e no avião |

## 2. Marca

| Parte | Referência | O que é |
|---|---|---|
| **Símbolo** | `Pranchas/logo/dumont-chapeu-2-equilibrado.svg` | **DESCARTADO (01/12/2026):** crítica do Impeccable (9/16): chapéu parado, lê como fedora/Red Hat, não diz "voo"; usuário: "esquece o chapéu". Buscando outro conceito. Histórico: o chapéu panamá do Dumont, chapado, uma cor, com a fita virando um rastro que atravessa a aba (gerado por IA, redesenhado em vetor). Versão 2 "equilibrado": corte vazando embaixo, copa suave. Sem degradê no logo. Prompts em `docs/prompts-logo.md` |
| **Logo e cor** | `refsss/logo/` | **Cor decidida:** degradê do rastro (azul-cobalto → branco → laranja/vermelho, granulado). Passa paz e confiança. Ideias de símbolo (letra + avião em espaço negativo) são só pontos de partida |
| **Paleta** | `refsss/refs-imagem/` | Ideias de paleta. `rtef1` (Letty) tem base na França: azul, creme, vinho |
| **Pranchas da marca** | `Pranchas/prancha1.png`, `prancha2.png` | Mesmo processo da Mango: prancha da marca, logo, cores, tipo, aplicações (uniforme, crachá, papelaria) |
| **Pictogramas** | — | Bagagem, portão, assento, refeição... Servem ao site, ao aeroporto e ao cartão de segurança |

## 3. Avião e bordo

| Parte | Referência | O que é |
|---|---|---|
| **Pintura do avião** | `refsss/aviaoref/` | O avião inteiro: fuselagem, motor, nariz e **cauda** (pensar com carinho, é a tela principal da marca) |
| **Kit de bordo** | `Pranchas/kit-ref.png` (Aero) | O que oferecemos nos voos: amenities, snacks, máscara, travesseiro, cartões. Por classe |
| **Menu / cardápio de bordo** | `Pranchas/kit-ref.png` | Cardápio de comidas e bebidas, peça própria e caprichada. Um por classe |
| **Cartão de segurança** | — | O cartão do bolso da poltrona: pictogramas e ilustração |

## 4. Digital

| Parte | Referência | O que é |
|---|---|---|
| **Site + planejar viagem** | `refsss/ideia-planejar viagem/` | Pesquisar um destino e a página se personaliza: paisagem do país com o nome gigante (CHINA. NORWAY.) |
| **Tickets** | `refsss/tickets/` | Pensar com carinho o cartão de embarque. Fedrigoni (tipografia editorial) e Aesper (painel de arte + dados) |
| **App** | — | Check-in, cartão de embarque no celular, status do voo |

## 5. Depois

- **Programa de milhas**: nome, níveis, cartão de membro
- **Aeroporto**: balcão de check-in, placa do portão, tag de mala, sala VIP
- **Tela de entretenimento de bordo**
- **Motion e som**: animação do logo, vídeo de segurança, som da marca
