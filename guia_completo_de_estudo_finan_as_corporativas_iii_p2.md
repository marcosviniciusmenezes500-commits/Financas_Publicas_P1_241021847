# Guia Completo de Estudo — Finanças Corporativas III (P2)

**Disciplina:** Finanças Corporativas III (CCA0177) — UnB / FACE  
**Conteúdo Programático:** Ross *et al.* (Capítulos 22, 25 e 30) e Assaf Neto (Capítulo 4)

---

## 1. Opções, Derivativos e Gestão de Riscos (Ross — Capítulos 22 e 25)

**Derivativos** são instrumentos financeiros cujo valor deriva do preço de um ativo subjacente (ações, commodities, taxas de juros, moedas ou índices). São utilizados com três finalidades principais: **hedge** (proteção contra oscilações adversas de preços), **especulação** (aposta na direção do mercado) e **alavancagem financeira**.

### Principais Modalidades de Derivativos (Comparativo)

| Característica | Contrato a Termo (*Forward*) | Contrato Futuro (*Futures*) | *Swap* |
| :--- | :--- | :--- | :--- |
| **Ambiente de Negociação** | Mercado de balcão (OTC) | Bolsa de valores (ex.: B3) | Mercado de balcão (OTC) |
| **Padronização** | Contratos personalizados (datas, volumes e ativos sob medida) | Contratos totalmente padronizados | Personalizado entre as partes |
| **Liquidez e Ajuste** | Baixa liquidez; liquidação apenas no vencimento | Alta liquidez; possui ajuste diário e margem de garantia | Baixa liquidez; liquidação periódica ou no vencimento |
| **Risco de Contraparte** | Elevado (risco direto de inadimplência da outra parte) | Muito baixo (garantido pela câmara de compensação) | Moderado a elevado (mitigado por garantias) |
| **Funcionamento Básico** | Compromisso de compra/venda futura a preço fixado hoje | Compromisso padronizado de compra/venda futura a preço fixado | Troca de fluxos financeiros (ex.: juros fixos por CDI + *spread*) sem troca do principal |

### Opções (*Calls* e *Puts*)

A opção é um contrato que confere ao titular (comprador) o **direito, mas não a obrigação**, de comprar ou vender um ativo subjacente a um **preço de exercício (*strike*, $K$)** em ou até uma **data de vencimento ($t$)**, mediante o pagamento inicial de um **prêmio** ao lançador (vendedor).

* **Classificação quanto ao exercício:** A **opção americana** pode ser exercida a qualquer momento até o vencimento, enquanto a **opção europeia** só pode ser exercida na data exata do vencimento.
* **Opção de Compra (*Call*):** Dá o direito de **comprar** o ativo pelo preço $K$. O titular só exerce se o preço de mercado no vencimento ($S_T$) for maior que $K$.
  * *In the money* (dentro do dinheiro): $S > K$ (há valor intrínseco).
  * *At the money* (no dinheiro): $S = K$.
  * *Out of the money* (fora do dinheiro): $S < K$ (expira sem valor).
* **Opção de Venda (*Put*):** Dá o direito de **vender** o ativo pelo preço $K$. O titular só exerce se o preço de mercado no vencimento ($S_T$) for menor que $K$.
  * *In the money* (dentro do dinheiro): $S < K$.
  * *Out of the money* (fora do dinheiro): $S > K$.
* **Paridade Put-Call (Opções Europeias):** Comprar uma ação ($S$) e uma *put* protetora ($P$) gera exatamente o mesmo resultado no vencimento que comprar uma *call* ($C$) e um título livre de risco com valor de face igual a $K$:
  $$S + P = C + K e^{-rt}$$

### Precificação de Opções: Modelo de Black-Scholes-Merton

O modelo calcula o preço teórico justo de opções **europeias** (sem pagamento de dividendos) a partir de cinco variáveis: preço atual do ativo ($S$), preço de exercício ($K$), tempo até o vencimento em anos ($t$), volatilidade anualizada do ativo ($\sigma$) e taxa de juros livre de risco contínua ($r$).

$$C = S \cdot N(d_1) - K e^{-rt} \cdot N(d_2)$$

$$P = K e^{-rt} \cdot N(-d_2) - S \cdot N(-d_1)$$

Onde $N(x)$ representa a função de distribuição normal cumulativa (probabilidade) e os parâmetros $d_1$ e $d_2$ são dados por:

$$d_1 = \frac{\ln\left(\frac{S}{K}\right) + \left(r + \frac{\sigma^2}{2}\right)t}{\sigma\sqrt{t}} \qquad \text{e} \qquad d_2 = d_1 - \sigma\sqrt{t}$$

* **Sensibilidade do preço da *Call*:** Aumenta quando sobem $S$, $t$, $\sigma$ ou $r$; diminui quando sobe $K$.
* **Sensibilidade do preço da *Put*:** Aumenta quando sobem $K$, $t$ (em geral) ou $\sigma$; diminui quando sobem $S$ ou $r$.

### Gestão de Riscos Corporativos e Estratégias de *Hedge* (Capítulo 25)

Empresas utilizam derivativos para neutralizar exposições a variações de preços de insumos/produtos, taxas de câmbio e taxas de juros:

* ***Short Hedge* (Posição Vendida):** Indicado para quem **possui o ativo ou receberá moeda estrangeira** no futuro (ex.: produtor de café, exportador) e teme a **queda** dos preços/câmbio. A empresa vende contratos futuros/a termo ou compra uma *put*.
* ***Long Hedge* (Posição Comprada):** Indicado para quem **precisará comprar o ativo ou pagar uma obrigação em moeda estrangeira** no futuro (ex.: importador, companhia aérea comprando combustível) e teme a **alta** dos preços/câmbio. A empresa compra contratos futuros/a termo ou compra uma *call*.
* **Riscos inerentes ao uso de derivativos:** **Risco de base** (diferença entre o preço à vista do ativo protegido e o preço do contrato futuro na liquidação), **risco de contraparte** (inadimplência em contratos de balcão) e **risco de liquidez/fluxo de caixa** (necessidade de caixa imediato para cobrir ajustes diários e chamadas de margem em bolsas).

---

## 2. Fusões, Aquisições e Desinvestimento (Ross — Capítulo 30)

Uma **tomada de controle (*takeover*)** consiste na transferência do controle de uma empresa-alvo (*target*) para uma empresa ofertante (*bidder*).

### Formas Jurídicas e Classificações Estratégicas

* **Incorporação:** Uma empresa absorve outra ($A + B \rightarrow A$). A incorporadora mantém sua personalidade jurídica e patrimônio consolidado, enquanto a incorporada deixa de existir. É juridicamente simples, mas exige aprovação em assembleia dos acionistas de ambas as companhias.
* **Fusão:** Duas ou mais empresas unem-se para formar uma **nova sociedade** ($A + B \rightarrow C$), extinguindo-se as empresas originais.
* **Aquisição de Ações (*Stock Acquisition*):** Compra de ações com direito a voto diretamente dos acionistas da empresa-alvo, frequentemente via **Oferta Pública de Aquisição (OPA / *Tender Offer*)**. Não exige aprovação da diretoria do alvo (permite aquisições hostis), mas acionistas minoritários relutantes podem atrasar a absorção total.
* **Aquisição de Ativos (*Asset Acquisition*):** Compra dos ativos específicos da empresa-alvo (exige votação dos acionistas da vendedora, mas evita assumir passivos ocultos da antiga sociedade).
* **Classificação quanto ao setor:**
  * **Horizontal:** Empresas do mesmo setor/concorrentes (ex.: banco comprando banco).
  * **Vertical:** Empresas de etapas diferentes da mesma cadeia produtiva (ex.: montadora comprando fabricante de autopeças).
  * **Conglomerada:** Empresas de ramos de atividade sem relação entre si.

### Sinergia e Fontes de Criação de Valor

A aquisição só cria valor econômico real se o valor da empresa combinada ($V_{AB}$) superar a soma dos valores individuais das empresas operando separadamente ($V_A + V_B$):

$$\text{Sinergia } (\Delta V) = V_{AB} - (V_A + V_B) = \sum_{t=1}^{n} \frac{\Delta FC_t}{(1+r)^t}$$

Onde $\Delta FC_t = FC_{AB,t} - (FC_{A,t} + FC_{B,t})$ é o fluxo de caixa incremental descontado a uma taxa $r$ compatível com o risco desses fluxos.

* **Fontes legítimas de sinergia:** Aumento de receitas (poder de mercado, marketing conjunto), redução de custos (economias de escala e de escopo), substituição de gestores ineficientes e ganhos tributários (aproveitamento de prejuízos fiscais acumulados / *Net Operating Losses* e aumento da capacidade de endividamento não utilizada).
* **Motivos que NÃO geram valor (Armadilhas):**
  1. **Crescimento do LPA (Ilusão Contábil):** Quando uma empresa com índice $P/L$ alto adquire outra com $P/L$ baixo via troca de ações, o Lucro por Ação (LPA) aumenta aritmeticamente sem que haja criação real de fluxo de caixa.
  2. **Diversificação Corporativa:** Os próprios acionistas podem diversificar suas carteiras comprando ações na bolsa a um custo muito inferior ao de uma aquisição empresarial.
* **Efeito de Cosseguro (*Coinsurance Effect*):** Quando duas empresas endividadas se fundem, a correlação imperfeita entre seus fluxos reduz o risco de falência da empresa combinada. Isso valoriza os títulos de dívida dos credores às custas dos acionistas (reduzindo o valor da opção implícita dos acionistas). Para evitar essa transferência de riqueza, os acionistas podem quitar dívidas antes da fusão ou emitir mais dívidas após a operação.

### Avaliação Financeira da Aquisição (VPL de M&A)

Seja $V_B^* = V_B + \Delta V$ o valor da empresa-alvo ajustado pelas sinergias para a adquirente:

* **Aquisição com Pagamento em Dinheiro (*Cash*):** Os acionistas da empresa-alvo recebem dinheiro e **não participam** dos ganhos ou perdas futuros da integração.
  $$VPL = (V_B + \Delta V) - \text{Custo em dinheiro} = \text{Sinergia} - \text{Prêmio}$$
  $$V_{AB} = V_A + (V_B^* - \text{Custo em dinheiro}) \qquad \text{e} \qquad P_{\text{ação pós-fusão}} = \frac{V_{AB}}{N_A}$$
* **Aquisição com Pagamento em Ações (*Stock*):** Os acionistas da empresa-alvo recebem ações da nova empresa, **compartilhando os riscos e benefícios** das sinergias. O custo real depende do percentual ($\alpha$) da empresa combinada que passa a pertencer aos antigos acionistas do alvo:
  $$V_{AB} = V_A + V_B + \Delta V \qquad \text{e} \qquad \alpha = \frac{N_{\text{novas ações}}}{N_A + N_{\text{novas ações}}}$$
  $$\text{Custo}_{\text{ações}} = (\alpha \times V_{AB}) - V_B \qquad \Rightarrow \qquad VPL = \text{Sinergia} - \text{Custo}_{\text{ações}}$$

### Táticas Defensivas contra Aquisições Hostis

Quando a administração da empresa-alvo resiste a uma oferta hostil, pode recorrer a mecanismos preventivos ou reativos:

* ***Poison Pills* (Pílulas de Veneno / *Share Rights Plans*):** Emissão de direitos que permitem aos acionistas atuais comprar ações com grande desconto caso um comprador hostil atinja determinado percentual acionário, diluindo fortemente o invasor.
* ***Poison Put* (Opção de Venda Defensiva):** Cláusula em títulos de dívida que dá aos credores o direito de exigir o resgate antecipado caso ocorra troca hostil de controle.
* ***Greenmail* (Recompra Direcionada):** A empresa-alvo recompra suas próprias ações detidas pelo potencial comprador hostil com um prêmio substancial para encerrar a ameaça.
* ***Standstill Agreement* (Acordo de Não Aquisição):** Contrato em que o potencial adquirente concorda em limitar sua participação acionária por um período em troca de compensação.
* ***White Knight* (Cavaleiro Branco):** A empresa-alvo busca um terceiro comprador amigável para evitar a tomada hostil.
* ***Crown Jewel* (Joias da Coroa) e *Lockup* (Acordo de Bloqueio):** Venda dos ativos mais valiosos da empresa-alvo (ou concessão de opção de compra desses ativos a um terceiro) para torná-la desinteressante ao comprador hostil.
* ***Shark Repellent* (Repelentes de Tubarões):** Alterações estatutárias, como conselho de administração escalonado (*staggered board*), exigência de supermaioria para aprovar fusões e **Cláusula de Preço Justo (*Fair Price Provision*)**.
* ***Dual Class Capitalization*:** Criação de duas classes de ações com direitos de voto desiguais para manter o controle nas mãos dos fundadores.
* ***Countertender Offer* (Defesa Pac-Man):** A empresa-alvo lança uma oferta pública para comprar a própria empresa ofertante.
* ***Bear Hug* (Abraço de Urso):** Tática de ataque na qual o ofertante faz uma proposta pública com preço muito elevado diretamente ao conselho da empresa-alvo, pressionando-o fiduciariamente a aceitar.

### Evidências Empíricas, Contabilização e Reestruturação

* **Quem ganha com M&A:** Os acionistas das **empresas-alvo** obtêm retornos extraordinários expressivos (especialmente em OPAs). Os acionistas das **empresas adquirentes** ganham muito pouco ou perdem valor, devido a falhas na integração pós-fusão, perda de capital intelectual, superpagamento (*hubris*) e competição no mercado de controle.
* **Contabilização (Método de Aquisição / *Purchase Method*):** Os ativos adquiridos são registrados pelo seu **valor justo de mercado**; qualquer valor pago acima desse montante é contabilizado como **Goodwill** (ágio por expectativa de rentabilidade futura), que não sofre amortização periódica, mas é submetido a testes anuais de redução ao valor recuperável (***impairment***).
* **LBO (*Leveraged Buyout*) e Fechamento de Capital:** Operação em que um grupo (frequentemente a própria diretoria — *MBO*) compra todas as ações em circulação para fechar o capital da companhia, financiando a transação majoritariamente com elevado endividamento.
* **Desinvestimento:** Reestruturação societária por meio da venda de divisões (*divestiture*), cisão com distribuição de ações de subsidiária aos acionistas atuais (*spin-off*) ou oferta pública inicial de parte de uma subsidiária (*equity carve-out*).

---

## 3. Sistema Financeiro Nacional e Bancos (Assaf Neto — Capítulo 4)

A **intermediação financeira** é o mecanismo pelo qual o sistema financeiro canaliza recursos dos **agentes superavitários (poupadores)** para os **agentes deficitários (tomadores de recursos)**, seja por meio de instituições intermediárias (bancos) ou diretamente via mercado de títulos.

### Funções da Moeda e Segmentação dos Mercados

* **Funções da Moeda:**
  * **Visão Clássica:** Meio de troca, unidade de conta e reserva de valor.
  * **Motivos de Demanda (Keynes):** Transação, precaução e especulação.
* **Segmentos do Mercado Financeiro:**
  1. **Mercado Monetário:** Operações de curtíssimo e curto prazos com altíssima liquidez, voltadas à gestão de caixa e execução da política monetária (Taxa Selic, operações compromissadas, *open market* do BCB, títulos públicos federais como LFT, LTN e NTN-B, e Depósitos Interfinanceiros — DI).
     * *Infraestruturas de custódia e liquidação:* **Sistema Selic** (gerido pelo Banco Central, custódia e liquidação de títulos públicos federais — não confundir com a *Taxa Selic*, meta definida pelo Copom) e **B3** (incorporou a antiga Cetip; registra e liquida títulos privados como CDB, LCI, LCA, debêntures e Letras Financeiras).
  2. **Mercado de Crédito:** Operações ativas das instituições financeiras (bancos e cooperativas de crédito) voltadas ao suprimento de recursos de curto e médio prazos para pessoas físicas e jurídicas (capital de giro, financiamentos, crédito pessoal).
  3. **Mercado de Capitais:** Captação direta de recursos de médio e longo prazos sem intermediação bancária tradicional (ações, debêntures). Divide-se em:
     * **Mercado Primário:** Emissão e colocação inicial de títulos (IPO, *follow-on*, novas debêntures); os recursos entram diretamente no caixa da companhia emissora.
     * **Mercado Secundário:** Negociação entre investidores de títulos já emitidos (ex.: pregão da B3); não gera nova captação para a empresa, mas garante liquidez e formação de preços.
  4. **Mercado Cambial:** Negociação de moedas estrangeiras e instrumentos de proteção cambial.

### Estrutura Regulatória do SFN e Ambiente Internacional

* **Conselho Monetário Nacional (CMN):** Órgão normativo máximo do SFN; formula as diretrizes das políticas monetária, creditícia e cambial (não executa operações nem fiscaliza diretamente).
* **Banco Central do Brasil (BCB):** Entidade supervisora e executora; fiscaliza bancos, cooperativas e fintechs de crédito, executa a política monetária, administra o Sistema Selic e zela pela estabilidade financeira.
* **Comissão de Valores Mobiliários (CVM):** Entidade supervisora do mercado de capitais; regula e fiscaliza ofertas públicas, ações, debêntures e fundos de investimento, exigindo transparência (*disclosure*) de informações e riscos para proteção dos investidores.
* **Mercado Brasileiro vs. Global:** O mercado brasileiro caracteriza-se por forte intermediação bancária ($\approx 80\%$), taxas de juros elevadas, forte regulação do BCB e intensa inovação tecnológica em pagamentos (PIX, Open Finance). Já os mercados globais desenvolvidos possuem maior participação de fundos institucionais, elevada liquidez em mercado de capitais e amplo uso de derivativos.

### Riscos Corporativos, Bancários e Regulação Prudencial (Basileia)

* **Risco Econômico vs. Risco Financeiro:**
  * **Risco Econômico (Operacional):** Decorre da natureza do negócio, vendas, custos e decisões de investimento; existe mesmo em empresas sem dívidas.
  * **Risco Financeiro:** Decorre da estrutura de capital (uso de capital de terceiros), aumentando a variabilidade do retorno dos acionistas em função das obrigações com juros e amortizações. Por assumirem o risco residual, os acionistas exigem retorno maior que os credores ($K_e > K_d$).
* **Principais Riscos da Atividade Bancária:**
  1. **Risco de Crédito:** Perda decorrente da inadimplência dos tomadores de empréstimos.
  2. **Risco de Mercado:** Oscilações nos preços de ativos, taxas de juros e câmbio que afetam as posições do banco.
  3. **Risco de Liquidez:** Descasamento entre prazos de captação (curto prazo, como depósitos à vista) e de aplicação (empréstimos de longo prazo — transformação de prazos).
  4. **Risco Operacional:** Falhas em sistemas, processos internos, fraudes ou eventos externos.
* **Acordo de Basileia (Regulação Prudencial):** Exige que os bancos mantenham capital próprio mínimo (**Patrimônio de Referência — PR**) proporcional ao risco de suas operações (**Ativos Ponderados pelo Risco — RWA**) para absorver perdas inesperadas e evitar crises sistêmicas.

$$\text{Índice de Basileia} = \frac{\text{Patrimônio de Referência (PR)}}{\text{Ativos Ponderados pelo Risco (RWA)}}$$

---

## Folha de Revisão Rápida (Levar para a Prova)

### Tabela Mestre de Fórmulas

| Tema | Fórmula | Observações de Prova |
| :--- | :--- | :--- |
| **Resultado Call (Comprador)** | $[\max(S_T - K, 0) - \text{Prêmio}] \times Q$ | Exerce apenas se $S_T > K$. |
| **Resultado Put (Comprador)** | $[\max(K - S_T, 0) - \text{Prêmio}] \times Q$ | Exerce apenas se $S_T < K$. |
| **Paridade Put-Call** | $S + P = C + K e^{-rt}$ | Válida para opções europeias sem dividendos. |
| **Black-Scholes (Call)** | $C = S \cdot N(d_1) - K e^{-rt} \cdot N(d_2)$ | $d_1 = \frac{\ln(S/K) + (r + \sigma^2/2)t}{\sigma\sqrt{t}}$ |
| **Black-Scholes (Put)** | $P = K e^{-rt} \cdot N(-d_2) - S \cdot N(-d_1)$ | $d_2 = d_1 - \sigma\sqrt{t}$ |
| **Swap de Juros** | $\text{Resultado} = \text{Nocional} \times (\text{Taxa Recebida} - \text{Taxa Paga})$ | Não há troca do valor principal. |
| **Sinergia (M&A)** | $\Delta V = V_{AB} - (V_A + V_B) = \sum \frac{\Delta FC_t}{(1+r)^t}$ | Em perpetuidade: $\Delta V = \frac{\Delta FC}{r}$. |
| **VPL M&A (Dinheiro)** | $VPL = (V_B + \Delta V) - \text{Pagamento} = \Delta V - \text{Prêmio}$ | $P_{\text{ação pós}} = \frac{V_A + V_B + \Delta V - \text{Pagamento}}{N_A}$. |
| **VPL M&A (Ações)** | $VPL = \Delta V - [(\alpha \cdot V_{AB}) - V_B]$ | $\alpha = \frac{N_{\text{novas}}}{N_A + N_{\text{novas}}}$; $P_{\text{ação pós}} = \frac{V_{AB}}{N_A + N_{\text{novas}}}$. |
| **Índice de Basileia** | $IB = \frac{PR}{RWA}$ | $PR_{\text{mínimo}} = IB_{\text{exigido}} \times RWA$ (ex.: $10,5\%$). |
| **Juros Compostos (Dias)** | $VF = VP \times (1 + i)^{\frac{n}{365}}$ | Usado em aplicações de curto prazo no mercado monetário. |

### Checklist de Pegadinhas e Regras de Bolso

1. **Hedge Cambial / Commodities:**
   * **Vai receber** dólar ou vender safra $\rightarrow$ medo de **queda** $\rightarrow$ **Vende** futuro/termo (*Short Hedge*) ou **compra *Put***.
   * **Vai pagar** dólar ou comprar insumo $\rightarrow$ medo de **alta** $\rightarrow$ **Compra** futuro/termo (*Long Hedge*) ou **compra *Call***.
2. **Incorporação vs. Fusão vs. Aquisição de Ações:**
   * **Incorporação:** $A + B \rightarrow A$ (exige assembleia de ambas).
   * **Fusão:** $A + B \rightarrow C$ (nova empresa; ambas originais somem).
   * **Aquisição de Ações (OPA):** Compra direta dos acionistas; dispensa assembleia e permite tomada hostil.
3. **O que NÃO gera valor em M&A:**
   * **Crescimento do LPA** por compra de empresa de $P/L$ menor é **ilusão contábil**.
   * **Diversificação** pura não gera valor (acionista diversifica mais barato na bolsa).
   * **Efeito Cosseguro:** Fusão de empresas endividadas reduz risco de falência e **transfere riqueza dos acionistas para os credores**.
4. **Dinheiro vs. Ações na Aquisição:**
   * Pagamento em **dinheiro**: adquirente fica com $100\%$ das sinergias (e $100\%$ do risco de integração).
   * Pagamento em **ações**: alvo torna-se sócio da empresa combinada e **compartilha** ganhos e perdas das sinergias.
5. **Sistema Financeiro Nacional (SFN):**
   * **CMN:** Normativo (cria regras) $\neq$ **BCB:** Supervisor dos bancos e executor da política monetária $\neq$ **CVM:** Supervisor do mercado de capitais (ações/debêntures).
   * **Sistema Selic:** Infraestrutura de custódia de títulos públicos $\neq$ **Taxa Selic:** Taxa básica de juros definida pelo Copom.
   * **Mercado Primário:** Dinheiro vai para a **empresa emissora** (IPO/emissão) $\neq$ **Mercado Secundário:** Negociação entre **investidores** (B3).