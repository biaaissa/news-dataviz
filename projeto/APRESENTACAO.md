# Eleições Brasil 2026 na mídia — dados, insights e roteiro de apresentação

> Material de apoio para a apresentação de 20 minutos do projeto de Visualização de Informação.
> Todos os números vêm de `relatorio/estatisticas.json`, gerado por `figuras.py`.

---

## Parte 1 — Os dados analisados

### 1.1 De onde vêm

| Item | Valor |
|---|---|
| **Fonte** | GDELT Global Knowledge Graph 2.0 (GKG), via Google BigQuery (`gdelt-bq.gdeltv2.gkg_partitioned`) |
| **O que é o GDELT** | Projeto que lê continuamente notícias online do mundo todo, em mais de 100 idiomas, e extrai automaticamente temas, pessoas, organizações, locais e tom |
| **Período** | 01/10/2026 a 30/10/2026 (UTC); 1º turno em **04/10** e 2º turno em **25/10** |
| **Critério de seleção** | Notícias com o tema `ELECTION` **e** menção ao Brasil, **ou** com URL contendo termos eleitorais (`eleic`, `segundo-turno`, `brazil…election`, `brasil…elección` etc.) |
| **Registros brutos** | 95.422 (95.403 após remover duplicatas) |
| **Registros analisados** | **81.980**, após excluir 13.423 páginas automáticas |
| **Veículos** | 3.924 |
| **Idiomas de origem** | 60; principais: português 42.685, espanhol 14.651, inglês 11.516, alemão 2.084 |
| **Mídia internacional** | 49,1% dos artigos analisados |

### 1.2 O que cada notícia traz (campos usados)

| Campo GKG | O que contém | Como foi usado |
|---|---|---|
| `DataHora` | Momento da publicação/coleta (a cada 15 min) | Séries temporais diárias e horárias |
| `Veiculo` / `URL` | Domínio e endereço da notícia | Ranking de veículos, separação nacional × internacional, detecção de candidatos no *slug* e tabela com links |
| `V2Tone` | Tom e outras 6 medidas de sentimento | Tom médio por dia, mídia, ator, tema, UF e idioma |
| `V2Themes` | Temas de uma taxonomia com mais de 2.000 códigos (ex.: `CORRUPTION`, `ELECTION_FRAUD`) | Mapa de calor da agenda; 30 temas traduzidos para o português |
| `V2Persons` / `V2Organizations` | Pessoas e organizações citadas | Visibilidade dos candidatos e rede de coocorrência |
| `V2Locations` | Locais citados, com país, código de estado (FIPS) e coordenadas | Mapa por UF e países mencionados |
| `TranslationInfo` | Idioma original (quando foi traduzido) | Idioma de origem e classificação da mídia |
| `GCAM` | Milhares de dimensões emocionais | **Não usado** (proposto como trabalho futuro) |

### 1.3 O que é o "tom"

**tom = % de palavras positivas − % de palavras negativas** do texto, segundo um dicionário de sentimento.
Vai de cerca de −10 a +10; o noticiário costuma ser levemente negativo (mediana ≈ −0,5).
Ele mede o **vocabulário emocional da notícia**, não a opinião do jornalista sobre um candidato, por isso serve
para **comparar** grupos e períodos.

### 1.4 Tratamentos feitos

1. **Exclusão de páginas automáticas:** 13.423 URLs do g1 no formato *"resultado das eleições 2026 em [cidade] – votação para presidente na [escola]"*.
2. **Normalização de nomes:** a tradução automática gera variantes, que foram unificadas ("Luiz Inacio Lula", "Luis Ignacio Lula", "Lewis Lula" → **Lula**; "Andrew Mendonca" → André Mendonça; "Guillaume Boulos" → Guilherme Boulos). Entidades que não são pessoas e créditos de fotógrafos foram removidos.
3. **Detecção de candidatos:** um artigo cita um ator se o nome está em `V2Persons` **ou** na URL.
4. **Nacional × internacional:** domínio `.br` ou texto em português = nacional, exceto Portugal, Angola, Moçambique e Cabo Verde.
5. **Tabelas "longas":** os campos com várias entradas por notícia viraram tabelas artigo–tema, artigo–pessoa, artigo–UF etc. (≈ 3,3 milhões de linhas), o que torna os filtros do dashboard instantâneos.

---

## Parte 2 — Insights

### Insight 1 — A visualização encontrou um erro nos dados
- **O que se viu:** picos enormes em 5–6/10 e 26/10, e o `globo.com` muito afastado dos demais veículos no gráfico de tom (+2,16, quando todos os outros grandes veículos ficam entre −1,1 e +0,1).
- **Causa (descoberta na aba Artigos):** 13.423 páginas geradas por robô com o resultado de cada seção eleitoral. O tom delas é **+3,12** porque são textos curtos com palavras como "escola" e "votação".
- **Por que importa:** sem o filtro, três conclusões sairiam erradas: o volume dos dias de apuração, o tom da mídia nacional e a visibilidade dos candidatos.
- **Mensagem:** a exploração visual também serve para **auditar a qualidade dos dados**.

### Insight 2 — O GDELT "não enxerga" o Lula
- Só **17%** das menções a Lula vêm do campo de pessoas; 89% são recuperadas pela URL. Para Jair Bolsonaro, 99% vêm do campo de pessoas.
- O reconhecedor de nomes falha com nomes de uma palavra só ("Lula"). Usando apenas o campo de pessoas, Lula pareceria **5 vezes menos citado** que Flávio Bolsonaro.
- Pelo mesmo motivo, as menções a "Jair Bolsonaro" na mídia nacional (119) estão subestimadas: a imprensa brasileira costuma escrever só "Bolsonaro".

### Insight 3 — A cobertura tem dois ciclos, e o 2º turno é mais internacional
- O volume atinge o máximo **no dia seguinte** a cada votação (5/10 e 26/10; pico de 10.230 artigos em 26/10) e cai rapidamente.
- Entre os turnos ficam ~1.000–2.000 artigos por dia, com quedas nos fins de semana.
- A mídia internacional representa **42%** da cobertura no 1º turno, **64%** no 2º turno e **71%** no pós-eleição.

### Insight 4 — A imprensa estrangeira é mais negativa
- Tom médio: **nacional −0,45 × internacional −1,58**, e a nacional fica acima **em todos os 30 dias**.
- A diferença é significativa (Mann–Whitney, p < 0,001) e tem efeito moderado (d de Cohen = 0,45).
- Idiomas mais negativos: francês (−2,60), alemão (−2,06) e inglês (−1,94). Menos negativos entre os estrangeiros: russo (−0,67) e espanhol (−1,15).
- As duas mídias chegam perto do neutro **nos dias de votação**, quando a cobertura é procedimental (comparecimento, apuração).

### Insight 5 — Os atores centrais e o tom associado
| Ator | Artigos | Tom (nacional) | Tom (internacional) |
|---|---|---|---|
| Flávio Bolsonaro | 27.325 | −0,67 | −1,55 |
| Lula | 26.631 | −0,40 | −1,25 |
| Jair Bolsonaro | 12.751 | −1,34 | −1,77 |
| Donald Trump | 8.516 | −1,05 | −2,15 |

- Flávio liderou a visibilidade no 1º turno, **Lula dominou o pico do 2º turno** e Flávio volta a liderar no pós-eleição.
- Lula aparece nas notícias de tom menos negativo nas duas mídias; Trump, nas mais negativas da mídia internacional.
- Candidatos derrotados no 1º turno (Caiado, Zema, Renan Santos) ficaram abaixo de 600 artigos cada.

### Insight 6 — A agenda muda a cada fase
| Fase | Temas em destaque |
|---|---|
| Pré-1º turno / 1º turno | Educação, Emprego (temas programáticos e procedimentais) |
| Entre turnos | **Economia (24%)** e **Preços (20%)**; degrau de Corrupção em **19/10** (primeiro debate e troca de desafios sobre quebra de sigilos bancários) |
| 2º turno | **Democracia (32%)**, Extremismo, Liberdades políticas |
| Pós-eleição | **Corrupção (até 46% em 28/10)**, **Fraude eleitoral (2% → 12%)**, Julgamento, Prisão |

- Os temas mais negativos são Fraude eleitoral (−2,84), Crime (−2,53) e Corrupção (−2,47).
- **Atenção:** o tema "Florestas/rios" aparece em 30–45% dos artigos em todas as fases. Provavelmente é um erro do classificador, que confunde "Rio" (de Janeiro, Grande do Sul…) com rio.

### Insight 7 — O pós-eleição virou notícia internacional
- É a fase **mais negativa** (internacional −2,25; nacional −1,27), e 71% dos artigos são estrangeiros.
- As manchetes tratam da reeleição de Lula, da contestação do resultado por Flávio Bolsonaro, da ida dele aos EUA e de declarações de Trump sobre suposta fraude.
- Trump aparece **90% das vezes em mídia estrangeira** e tem seu pico nessa fase (3.342 artigos).
- ⚠️ Esses fatos vêm das manchetes indexadas, não de fonte oficial; confira com o TSE.

### Insight 8 — Rede e geografia
- **Rede** (35 pessoas, ≥ 40 artigos em comum): o núcleo é formado por Jair Bolsonaro, Flávio, Trump e Lula, cercados por Milei, Sheinbaum, Putin e Netanyahu. A eleição foi lida dentro da **geopolítica das Américas**.
- **Michelle Bolsonaro** tem a maior centralidade de intermediação (0,31): ela "liga" o núcleo a atores do Congresso e do Judiciário (Tebet, Alcolumbre, Dallagnol, André Mendonça).
- **Mapa:** SP (16.130), DF (13.737) e RJ (7.799) concentram as menções; o DF aparece por sediar TSE, STF e governo.
- Pernambuco tem o maior saldo de menções favorável a Lula (+0,20); o DF é o único dos dez estados mais citados com saldo favorável a Flávio.
- **Países mais citados junto à eleição:** EUA (25.401), Argentina (12.552) e Reino Unido (5.432).

---

## Parte 3 — Roteiro com as falas (20 minutos)

### Como usar este roteiro

- Cada fala tem um **tempo reservado (⏱)** e o intervalo no cronômetro (**início → fim**).
- As falas dos slides ficam entre **100 e 125 palavras por minuto**, um ritmo calmo, com espaço para pausas. Nas demonstrações ao vivo há menos texto (60 a 110 palavras por minuto), para sobrar tempo para os cliques.
- **[AÇÃO]** indica o que fazer na tela *antes ou durante* a fala.
- Trechos entre colchetes, como [nome A], devem ser preenchidos.
- Não é preciso decorar palavra por palavra: o importante é cumprir os tempos e passar as ideias em negrito.
- As falas estão no plural ("nós") porque o trabalho é apresentado por três pessoas; a divisão de quem fala cada trecho está na seção *Divisão entre as três pessoas*.
- Em relação à versão de 30 minutos, os slides de teoria foram fundidos (Shneiderman, Keim e interação num só), extração e fluxo viraram um slide, lições e conclusões também, e as descobertas foram enxugadas sem deixar de fora nenhum dos oito insights da Parte 2 (saíram só detalhes, como a visão horária, o histograma de tom, o tom por tema, a Michelle Bolsonaro na rede e o saldo Lula × Flávio por UF).

### Divisão entre as três pessoas

Cada pessoa fala cerca de 6 minutos seguidos, sem alternar. Quem apresenta um trecho também opera o dashboard nele.

| Pessoa | Trecho | Cronômetro | Duração | Tela |
|---|---|---|---|---|
| **A** | Slides 1–7: abertura, perguntas, teoria, codificação, GDELT e tom, extração e fluxo, tratamentos | 00:00 → 06:00 | 6 min | Só slides |
| **B** | Tour do dashboard, slide 8 (design), 5.1 (erro nos dados), 5.2 (viés do Lula) e 5.3 (ritmo da cobertura) | 06:00 → 11:45 | 5 min 45 s | Dashboard |
| **C** | 5.4 (nacional × internacional), 5.5 (agenda), 5.6 (pós-eleição, rede e mapa), slides 9 e 10 (limitações, lições e conclusões) | 11:45 → 18:00 | 6 min 15 s | Dashboard, depois slides |
| **Todos** | Slide 11 e perguntas | 18:00 → 20:00 | 2 min | Slides |

- **Trocas:** são só duas, e cada uma tem uma frase de passagem já escrita no roteiro (fim do slide 7 e início da primeira fala de cada trecho seguinte).
- **Quem não está falando** deixa o próximo trecho pronto: B confere o dashboard (filtros no padrão, botão de páginas automáticas ligado) enquanto A fala, e C deixa a aba *Linha do tempo* à mão enquanto B termina o 5.3.
- **Ensaio:** B tem o trecho com mais cliques (5.1 e 5.2, as duas descobertas que nunca devem ser cortadas); A pode ensaiar só com os slides.
- **Perguntas:** cada um responde sobre o que apresentou. A: teoria e tom. B: dados, tratamentos e erros nos dados. C: tema, nacional × internacional, pós-eleição e limitações.
- **Se o ritmo atrasar:** o plano de corte vale para a dupla do trecho afetado; quem está falando corta, os outros não precisam mudar nada.

### Marcos de controle

Confiram o cronômetro nestes pontos. Se estiverem atrasados, usem o *Plano de corte* no fim desta parte.

| Cronômetro | Vocês devem estar começando… | Quem fala |
|---|---|---|
| 04:00 | Slide 6 (Extração e fluxo) | A |
| **06:00** | Demonstração: tour do sistema | **B assume** |
| 07:30 | Descoberta 5.1 (o erro nos dados) | B |
| **11:45** | Descoberta 5.4 (nacional × internacional) | **C assume** |
| 16:00 | Slide 9 (Limitações) | C |
| 18:00 | Slide 11 (Obrigados/perguntas) | Todos |

### Visão geral

| Tempo | Bloco | Telas |
|---|---|---|
| 00:00 – 01:30 | 1. Abertura | Slides 1–2 |
| 01:30 – 04:00 | 2. Fundamentação teórica | Slides 3–5 |
| 04:00 – 06:00 | 3. Dados e pré-processamento | Slides 6–7 |
| 06:00 – 07:30 | 4. Sistema e decisões de design | Demonstração + Slide 8 |
| 07:30 – 16:00 | 5. Descobertas | Demonstração ao vivo |
| 16:00 – 18:00 | 6. Limitações, lições e conclusões | Slides 9–10 |
| 18:00 – 20:00 | 7. Encerramento e perguntas | Slide 11 |

> **Antes de começar:** deixe o dashboard aberto (`streamlit run app.py`), com os filtros no padrão e o botão "Excluir páginas automáticas" **ligado**. Clique uma vez em cada aba para que elas já estejam carregadas. Deixe a pasta `relatorio/figuras/` aberta como plano B.

---

## 🎤 PESSOA A — 00:00 → 06:00

### BLOCO 1 — Abertura (00:00 – 01:30)

#### Slide 1 — Título · ⏱ 30 s (00:00 → 00:30)
**Na tela:** título do trabalho, os nossos nomes e uma imagem do dashboard.

> "Boa tarde a todos. Somos [nome A], [nome B] e [nome C], e vamos apresentar a exploração visual da cobertura da imprensa sobre as eleições brasileiras de 2026.
> Em outubro, o Brasil escolheu presidente em dois turnos, nos dias 4 e 25. Nesse mês, quase cem mil notícias, escritas em sessenta idiomas, falaram dessa eleição."

#### Slide 2 — Perguntas de pesquisa · ⏱ 1 min (00:30 → 01:30)
**Na tela:** a pergunta central e as cinco perguntas (Q1 a Q5).

> "A pergunta central é: **o que a visualização interativa consegue revelar sobre como a imprensa, no Brasil e no mundo, cobriu essa disputa?**
> Ela se divide em cinco perguntas: como o **volume e o tom** da cobertura evoluíram no mês; se a imprensa **internacional** enquadra a eleição de forma diferente da **nacional**; quais **atores** dominaram a cobertura, e com que tom; quais **temas** formaram a agenda em cada fase; e como os atores se **relacionam** e quais **regiões** do país aparecem mais.
> O trabalho se encaixa no segundo caso do enunciado: construímos um sistema com bibliotecas prontas e concentramos o esforço na análise. Por isso, a maior parte do tempo vai para as descobertas, que vamos mostrar ao vivo no dashboard."

---

### BLOCO 2 — Fundamentação teórica (01:30 – 04:00)

#### Slide 3 — Visualização exploratória e interação · ⏱ 1 min (01:30 → 02:30)
**Na tela:** o mantra de Shneiderman, os quatro tipos de dado e as quatro interações (filtrar, derivar, navegar, coordenar).

> "Visualização de informação é o uso de representações visuais interativas para **ampliar a cognição**. Na análise exploratória, as hipóteses **surgem durante a interação** com os dados.
> O princípio que guiou o projeto foi o mantra de Shneiderman: **visão geral primeiro, depois zoom e filtro, e detalhes sob demanda**. O dashboard segue essa ordem: indicadores e séries no topo, filtros para recortar e uma tabela com os links das notícias como detalhe.
> Pela classificação de Keim, o trabalho combina **quatro tipos de dado**: temporal, multidimensional, relacional e geográfico. E usa as quatro interações de Heer e Shneiderman: **filtrar**, **derivar** medidas como o tom médio, **navegar** com zoom e **coordenar**, porque todas as visões respondem aos mesmos filtros."

#### Slide 4 — Codificação visual · ⏱ 45 s (02:30 → 03:15)
**Na tela:** pequenos exemplos de linha, mapa de calor, escala divergente, círculos proporcionais e grafo.

> "Para escolher os gráficos, seguimos Munzner: a codificação depende do tipo de atributo.
> **Quantidades** usam posição e comprimento, os canais mais precisos: linhas e barras. **Intensidade** usa a luminosidade de uma só cor, nos mapas de calor. O **tom** tem um zero com significado, então usa escala divergente: laranja para negativo e azul-petróleo para positivo.
> No **mapa**, usamos círculos proporcionais, para que estados grandes como o Amazonas não dominem a imagem. E a **rede** usa um algoritmo de forças, com comunidades detectadas por modularidade."

#### Slide 5 — GDELT e o tom · ⏱ 45 s (03:15 → 04:00)
**Na tela:** descrição do GDELT e a conta do exemplo de tom.

> "A fonte dos dados é o **GDELT**, que lê continuamente notícias do mundo inteiro, em mais de cem idiomas, e extrai temas, pessoas, organizações, locais e tom.
> O tom é o **percentual de palavras positivas menos o de negativas**. Um texto de quinhentas palavras, com quinze positivas e vinte negativas, tem três menos quatro, ou seja, **tom menos um**.
> Ele mede o **vocabulário** da notícia, não a opinião do jornalista. Por isso serve para **comparar** grupos e períodos."

---

### BLOCO 3 — Dados e pré-processamento (04:00 – 06:00)

#### Slide 6 — Extração e fluxo do sistema · ⏱ 1 min (04:00 → 05:00)
**Na tela:** resumo da consulta SQL, o número de registros, um exemplo de registro bruto do campo de locais
(`4#Sao Paulo, Sao Paulo, Brazil#BR#BR27#...#-23.53#-46.61#...`) e o diagrama BigQuery → Parquet → pré-processamento → módulo de agregação → dashboard e relatório.

> "Os dados vieram de uma consulta SQL no **BigQuery**: notícias de 1º a 30 de outubro com o tema eleição e menção ao Brasil, ou com termos eleitorais no endereço. Foram **95 mil registros**.
> Cada notícia traz campos empacotados, como este local: o tipo, o nome, o país, o código BR27 de São Paulo e as coordenadas.
> O pré-processamento desempacota tudo em **tabelas longas**, que ligam cada notícia a um tema, a uma pessoa ou a um estado: cerca de **3,3 milhões de linhas**, o que deixa os filtros instantâneos. Um único módulo de agregação alimenta o **dashboard**, em Streamlit e Plotly, e as **figuras do relatório**; assim, os números do painel e do artigo são os mesmos."

#### Slide 7 — Tratamentos · ⏱ 1 min (05:00 → 06:00)
**Na tela:** os tratamentos, com os exemplos de nomes distorcidos.

> "No pré-processamento, classificamos cada notícia como **nacional**, se o domínio termina em ponto br ou o texto original é em português, ou como **internacional**.
> Também **normalizamos os nomes**. Como quase tudo passa por tradução automática, os nomes chegam distorcidos: Lula vira 'Lewis Lula', André Mendonça vira 'Andrew Mendonca' e Guilherme Boulos vira 'Guillaume Boulos'.
> Removemos entidades que não são pessoas e créditos de fotógrafos, e mantivemos as datas em UTC, para que todos os dias fiquem completos.
> Mas houve **mais dois tratamentos importantes, que só descobrimos explorando os dados visualmente**. Esses o [nome B] vai mostrar ao vivo agora."

---

## 🎤 PESSOA B — 06:00 → 11:45

### BLOCO 4 — Sistema e decisões de design (06:00 – 07:30)

#### Demonstração — Tour do sistema · ⏱ 1 min (06:00 → 07:00)

**1.** **[AÇÃO]** Troque para o dashboard e mostre a linha de filtros e os indicadores. · ⏱ 30 s (06:00 → 06:30)
> "Com a teoria e os dados apresentados, vamos ao dashboard. Este é ele. No topo há uma **única linha de filtros**: período, tipo de mídia, idioma de origem, veículo e um botão para excluir páginas automáticas, que explicamos daqui a pouco. Esses filtros valem para **todas** as abas, e os indicadores logo abaixo se atualizam a cada recorte."

**2.** **[AÇÃO]** Clique rapidamente em cada uma das sete abas e volte para *Linha do tempo*. · ⏱ 30 s (06:30 → 07:00)
> "O conteúdo está em sete abas: linha do tempo, candidatos, temas, geografia, rede de atores, veículos e idiomas e, por último, a tabela de artigos, que leva à notícia original. É o nível de **detalhes sob demanda**. Todos os gráficos têm tooltip e zoom, e linhas verticais marcam os dois turnos."

#### Slide 8 — Decisões de design · ⏱ 30 s (07:00 → 07:30)
**Na tela:** Lula = vermelho, Flávio = azul; paleta testada para daltonismo; rótulos diretos; sem dois eixos.

> "Três decisões de design. A **cor segue a entidade**, não o ranking: o Lula é sempre vermelho e o Flávio Bolsonaro sempre azul, com qualquer filtro. A paleta foi **validada para os três tipos de daltonismo** e, como um par de cores ficou no limite, acrescentamos **rótulos diretos** nas linhas. E nenhum gráfico tem dois eixos verticais, que criam correlações falsas."

---

### BLOCO 5 — Descobertas, ao vivo (07:30 – 16:00)

#### 5.1 — O erro nos dados ⭐ · ⏱ 2 min (07:30 → 09:30)

**1.** **[AÇÃO]** Aba *Linha do tempo* → **desligue** "Excluir páginas automáticas". · ⏱ 30 s (07:30 → 08:00)
> "Esta é a primeira descoberta, e a mais importante. Sem nenhum tratamento, o volume mostrava estes picos: **mais de onze mil notícias no dia 5 e catorze mil no dia 26**. Picos depois da votação são esperados, mas esses pareciam grandes demais."

**2.** **[AÇÃO]** Aba *Veículos e idiomas* → aponte o `globo.com` isolado à direita. · ⏱ 25 s (08:00 → 08:25)
> "Ao mesmo tempo, no tom por veículo, o globo ponto com aparecia **completamente isolado**, com tom médio de mais dois. Todos os outros grandes veículos ficavam entre menos um e zero."

**3.** **[AÇÃO]** Aba *Artigos* → digite `zona-eleitoral` → abra uma das URLs. · ⏱ 35 s (08:25 → 09:00)
> "Então fomos para os detalhes. Buscando os endereços, encontramos **13.423 páginas geradas por robô**, uma para cada seção eleitoral: 'resultado das eleições em tal cidade, votação para presidente na escola tal'. O tom delas é mais três, porque são textos curtos cheios de palavras como 'escola' e 'votação'."

**4.** **[AÇÃO]** **Religue** o botão e volte para *Linha do tempo*. · ⏱ 30 s (09:00 → 09:30)
> "Religando o filtro, os picos voltam ao tamanho real. Sem essa descoberta, concluiríamos que a mídia nacional foi positiva e erraríamos o volume e a visibilidade dos candidatos.
> Foi exatamente o mantra: **a visão geral mostrou a anomalia, o filtro isolou o veículo e os detalhes mostraram a causa**."

#### 5.2 — O GDELT não enxerga o Lula · ⏱ 1 min (09:30 → 10:30)

**1.** **[AÇÃO]** Aba *Candidatos* → role até o gráfico *Fonte da detecção*. · ⏱ 1 min (09:30 → 10:30)
> "A segunda descoberta também é sobre os dados. Este gráfico mostra de onde vem cada menção: do campo de pessoas do GDELT, em azul, ou do endereço da notícia, em laranja.
> Para Jair Bolsonaro, **noventa e nove por cento** vêm do campo de pessoas. Para o Lula, só **dezessete por cento**: o reconhecedor de nomes falha com nomes de uma palavra só.
> Usando só esse campo, que é o mais comum, o Lula pareceria **cinco vezes menos citado** que o Flávio Bolsonaro. Por isso, uma notícia cita um candidato se o nome aparece no campo de pessoas **ou** no endereço."

#### 5.3 — Ritmo da cobertura e dos candidatos · ⏱ 1 min 15 s (10:30 → 11:45)

**1.** **[AÇÃO]** Aba *Linha do tempo* → gráfico de volume diário. · ⏱ 35 s (10:30 → 11:05)
> "Sem as páginas automáticas, ficam **dois ciclos** bem claros. O pico é **no dia seguinte** à votação: 5 e 26 de outubro, com 10.230 notícias neste último. Entre os turnos, de mil a dois mil por dia.
> E a mídia internacional ganha peso: **42%** da cobertura no primeiro turno, **64%** no segundo e **71%** no pós-eleição."

**2.** **[AÇÃO]** Aba *Candidatos* → gráfico de visibilidade diária; troque a métrica para *Participação (% dos artigos do dia)*. · ⏱ 40 s (11:05 → 11:45)
> "Nos candidatos, o Flávio Bolsonaro, em azul, liderou o **primeiro turno**; o Lula, em vermelho, dominou o pico do **segundo turno**; e o Flávio volta a liderar no pós-eleição, por um motivo que a [nome C] vai mostrar daqui a pouco.
> Em percentual das notícias do dia, o padrão se mantém. Os derrotados no primeiro turno, como Caiado, Zema e Renan Santos, ficaram abaixo de seiscentas notícias cada."

## 🎤 PESSOA C — 11:45 → 18:00

#### 5.4 — Nacional × internacional · ⏱ 1 min 30 s (11:45 → 13:15)

**1.** **[AÇÃO]** Aba *Linha do tempo* → gráfico de tom diário. · ⏱ 45 s (11:45 → 12:30)
> "Passando para a segunda pergunta: nacional contra internacional. A linha azul, da mídia nacional, fica acima da laranja **em todos os trinta dias**. A média nacional é **menos zero vírgula quarenta e cinco**, e a internacional, **menos um vírgula cinquenta e oito**: uma diferença estatisticamente significativa, com efeito moderado.
> As duas se aproximam do neutro nos dias de votação, quando a cobertura fala de comparecimento e apuração."

**2.** **[AÇÃO]** Aba *Veículos e idiomas* → gráfico de idiomas. · ⏱ 20 s (12:30 → 12:50)
> "Por idioma, **francês, alemão e inglês** são os mais negativos; **russo e espanhol**, os menos negativos entre os estrangeiros. Então não é só efeito da tradução."

**3.** **[AÇÃO]** Aba *Candidatos* → gráfico *Tom por ator e tipo de mídia*. · ⏱ 25 s (12:50 → 13:15)
> "Por candidato, o Lula aparece nas notícias de tom **menos negativo** nas duas mídias, e o Trump nas **mais negativas** da imprensa internacional. Lembrando: é o clima das notícias, não um julgamento sobre a pessoa."

#### 5.5 — A agenda muda a cada fase · ⏱ 1 min 30 s (13:15 → 14:45)

**1.** **[AÇÃO]** Aba *Temas* → mapa de calor *Temas por fase*. · ⏱ 45 s (13:15 → 14:00)
> "Agora a agenda. Este mapa de calor mostra o percentual de notícias de cada fase em cada tema.
> Antes e durante o primeiro turno, aparecem **educação e emprego**. Entre os turnos, sobem **economia**, com vinte e quatro por cento, e **preços**, com vinte. No segundo turno, **democracia** chega a trinta e dois por cento. E no pós-eleição explodem **corrupção e fraude eleitoral**."

**2.** **[AÇÃO]** Suba até o mapa de calor diário e aponte a linha *Corrupção* no dia 19/10. · ⏱ 25 s (14:00 → 14:25)
> "No mapa diário, há um degrau de corrupção no **dia 19**. Ele coincide com o primeiro debate do segundo turno e com uma troca de desafios sobre **quebra de sigilos bancários**."

**3.** **[AÇÃO]** Aponte a linha *Florestas/Amazônia* no mapa de calor. · ⏱ 20 s (14:25 → 14:45)
> "Um alerta: 'florestas e rios' aparece em trinta a quarenta e cinco por cento das notícias, o tempo todo. Provavelmente o classificador confunde '**Rio**', de Rio de Janeiro, com rio."

#### 5.6 — Pós-eleição, rede e mapa · ⏱ 1 min 15 s (14:45 → 16:00)

**1.** **[AÇÃO]** No filtro *Período*, selecione 27/10 a 30/10 e mostre os indicadores. · ⏱ 35 s (14:45 → 15:20)
> "No pós-eleição, de 27 a 30 de outubro, **setenta e um por cento** das notícias são estrangeiras, e é a fase **mais negativa** do mês. Pelas manchetes, elas tratam da contestação do resultado pelo Flávio, da ida dele aos Estados Unidos e de declarações do Trump sobre suposta fraude. Ressaltamos: é **o que as manchetes dizem**; o resultado oficial é do TSE."

**2.** **[AÇÃO]** Volte o período para o mês inteiro → aba *Rede de atores* → depois aba *Geografia*. · ⏱ 40 s (15:20 → 16:00)
> "Na rede de pessoas, os Bolsonaro, o Lula e o Trump estão no centro, cercados por **Milei, Sheinbaum, Putin e Netanyahu**: a eleição foi lida dentro da **geopolítica das Américas**.
> No mapa, **São Paulo, Distrito Federal e Rio** concentram as menções; o DF aparece por sediar TSE, STF e governo."

---

### BLOCO 6 — Limitações, lições e conclusões (16:00 – 18:00)

#### Slide 9 — Limitações · ⏱ 45 s (16:00 → 16:45)
**Na tela:** as quatro limitações.

> "Voltando aos slides, as limitações. A principal é o **tom**: ele conta palavras, quase sempre sobre uma tradução automática, e **não sabe a quem o sentimento se dirige**. 'Lula venceu e Flávio sofreu dura derrota' mistura positivo e negativo para pessoas diferentes.
> Além disso, há **erros de tradução e de classificação**, o GDELT **não é uma amostra representativa** da imprensa, e a divisão entre nacional e internacional é uma **aproximação**."

#### Slide 10 — Lições e conclusões · ⏱ 1 min 15 s (16:45 → 18:00)
**Na tela:** as lições sobre visualização, as três mensagens e os trabalhos futuros.

> "A lição sobre visualização é que ela não serviu só para mostrar resultados, mas para **chegar neles de forma correta**: a **visão geral** revelou as anomalias, os **detalhes sob demanda** mostraram a causa, e **visualizar a qualidade dos próprios dados** evitou uma conclusão errada sobre os candidatos.
> Para concluir, três mensagens. Primeira: a exploração visual **encontrou e corrigiu dois problemas sérios** nos dados, as páginas automáticas e o viés contra o nome do Lula. Segunda: a **imprensa internacional foi consistentemente mais negativa** que a nacional, e ganhou peso a cada fase. Terceira: a agenda migrou de **propostas para economia, depois para democracia, e terminou em corrupção e fraude**.
> Como trabalhos futuros, queremos usar as dimensões emocionais do GDELT, analisar o tom frase a frase e comparar com as eleições de 2018 e 2022."

---

## 🎤 TODOS — 18:00 → 20:00

### BLOCO 7 — Encerramento (18:00 – 20:00)

#### Slide 11 — Obrigados e perguntas · ⏱ 15 s de fala + até 1 min 45 s de perguntas (18:00 → 20:00)
**Na tela:** "Obrigados!", os nossos contatos e o link ou caminho do código.

> "Muito obrigados pela atenção. O código, o dashboard e o relatório estão disponíveis. Ficamos à disposição para perguntas."

Use as respostas da seção *Perguntas prováveis*, logo abaixo. Se ninguém perguntar, ofereça à turma uma busca ao vivo na aba **Artigos** (ex.: `debate`, `urna`, `pesquisa`).

---

### Plano de corte (se o tempo encurtar)

| Tempo disponível | O que cortar (e quanto você ganha) |
|---|---|
| **~17 min** | Corte o slide 4, de codificação visual, e diga só a frase da escala divergente no slide 5 (−40 s). Em 5.4, pule a fala 2, dos idiomas (−20 s). Em 5.5, pule a fala 3, das florestas (−20 s). Em 5.6, pule a fala 2, da rede e do mapa (−40 s). Encurte as perguntas para 1 min (−45 s). Total: cerca de 3 min a menos. |
| **~15 min** | Além do anterior: corte o slide 8, de decisões de design (−30 s). No tour, fique só com a fala 1 (−30 s). No slide 6, pule a explicação do registro bruto (−20 s). Em 5.3, pule a fala 2, da visibilidade dos candidatos (−40 s). No slide 10, pule o parágrafo das lições (−25 s). Total: cerca de 5 min 20 s a menos. Ajuste os demais tempos proporcionalmente. |
| **Qualquer duração** | **Nunca corte o 5.1** (erro nos dados) nem o **5.2** (viés do Lula): são as descobertas mais originais do trabalho. |

---

## Perguntas prováveis e respostas curtas

| Pergunta | Resposta |
|---|---|
| *"O tom negativo significa que a imprensa foi contra o candidato?"* | Não. O tom mede o vocabulário do texto inteiro e não identifica o alvo. Ele indica o clima das notícias em que o ator aparece, e serve para comparar. |
| *"Por que não usou um mapa coroplético?"* | Estados grandes como AM e PA dominariam visualmente mesmo com poucas menções. Símbolos proporcionais codificam o volume pela área do círculo, independente do tamanho do estado. |
| *"Como garantiu que as páginas removidas eram mesmo automáticas?"* | Pelo padrão fixo de URL e pela inspeção manual de amostras na aba Artigos; 99,7% delas são do g1. O botão permite comparar com e sem elas. |
| *"A diferença nacional × internacional não é efeito da tradução?"* | Pode haver parte disso; é uma limitação declarada. Mas o padrão aparece também entre idiomas estrangeiros (russo −0,67 contra francês −2,60), o que indica diferença de enquadramento, e não só de tradução. |
| *"Por que Flávio tem mais menções que Lula?"* | Os totais são próximos (27,3 mil × 26,6 mil). O Flávio é muito citado no pós-eleição pela contestação do resultado, e o Lula ainda pode estar subestimado pelo viés de detecção. |
| *"Os resultados da eleição vêm de onde?"* | Das manchetes indexadas pelo GDELT. O trabalho analisa a **cobertura**, não o resultado oficial, que deve ser consultado no TSE. |

## Checklist do dia

- [ ] `streamlit run app.py` testado no computador da apresentação
- [ ] Filtros no padrão e botão de páginas automáticas **ligado** antes de começar
- [ ] Abas que serão usadas já carregadas uma vez (o primeiro carregamento demora alguns segundos)
- [ ] Pasta `relatorio/figuras/` aberta como plano B
- [ ] Ensaiar o bloco 5.1 (é o que mais impressiona e o que tem mais cliques)
- [ ] Combinar quem é A, B e C e preencher os nomes nas falas e nas frases de passagem
- [ ] Ensaiar as duas trocas (06:00 e 11:45) em voz alta, com o dashboard
- [ ] Cronômetro visível, com os marcos de controle (04:00, 07:30, 11:45, 16:00, 18:00) anotados
