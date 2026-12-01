# Lumina Miner

> Um agente de IA que garimpa ofertas **low ticket** no Brasil com sinais de escala, confere página e checkout e entrega uma ficha pronta para você modelar a sua versão.

**Faixa de preço:** R$ 9,90 a R$ 97 · **Fonte:** Biblioteca de Anúncios da Meta · **Idioma:** português


> ### 🔔 O pedágio é um só
>
> Este material é **100% gratuito**, e eu não cobro nada por ele. Em troca, peço só uma coisa:
>
> **👉 Siga [@lumina_company](https://www.instagram.com/lumina_company/) no Instagram.**
>
> Lá eu compartilho mais skills, agentes e estratégias de venda online.

---

## Sumário

- [Recomendo usar com o OpenBot](#recomendo-usar-com-o-openbot)
- [O que é](#o-que-é)
- [Para quem é](#para-quem-é)
- [Como funciona](#como-funciona)
- [Requisitos](#requisitos)
- [Instalação](#instalação)
- [Primeiro uso](#primeiro-uso)
- [Comandos](#comandos)
- [Critérios de aprovação](#critérios-de-aprovação)
- [A ficha de cada oferta](#a-ficha-de-cada-oferta)
- [Rotina diária](#rotina-diária)
- [Como adaptar para o seu nicho](#como-adaptar-para-o-seu-nicho)
- [Do garimpo à sua oferta](#do-garimpo-à-sua-oferta)
- [Problemas comuns](#problemas-comuns)
- [Perguntas frequentes](#perguntas-frequentes)
- [Aviso](#aviso)

---

## Recomendo usar com o OpenBot

Esta skill foi feita para agentes do **[OpenBot](https://openbot.run)** e é nele que eu uso. Ele é um aplicativo gratuito para computador que roda agentes de IA como uma equipe, usando o plano do ChatGPT, Claude, Gemini ou Grok que você já paga, ou um modelo próprio.

Por que combina com o minerador:

- cada agente tem acesso a navegador, que é o requisito da skill;
- dá para agendar a rotina diária "Trazer as 10 melhores ofertas do dia";
- cada agente guarda o seu histórico de trabalho, o que ajuda a não repetir ofertas;
- código e site: [github.com/nightly-labs/openbot](https://github.com/nightly-labs/openbot).

A skill também funciona em outros agentes. O passo a passo está em [Instalação](#instalação).

---

## O que é

O Lumina Miner é uma **skill**: um conjunto de instruções em texto ([`SKILL.md`](SKILL.md)) que você entrega a um agente de IA com acesso a navegador. A partir dela, o agente passa a trabalhar como um minerador de ofertas.

Não é um programa, não tem instalador, não pede chave de API própria e não coleta dados. É um arquivo que você pode ler inteiro em poucos minutos e editar como quiser.

## Para quem é

- Quem está procurando o primeiro produto digital para vender.
- Quem já vende e quer ideias de novas ofertas, bumps e upsells.
- Gestores de tráfego que precisam de referências de criativo em nichos específicos.
- Quem cansou de passar horas rolando a Biblioteca de Anúncios na mão.

## Como funciona

```
1. BUSCA      termos do nicho e de oferta na Biblioteca de Anúncios (Brasil, ativos)
      ↓
2. FILTRO     está no escopo? preço entre R$ 9,90 e R$ 97? é material digital pronto?
      ↓
3. CONFERE    abre a página de vendas e o checkout para ver o preço
      ↓
4. APROVA     exige pelo menos 2 sinais de escala
      ↓
5. FICHA      organiza tudo, com links e ideia de modelagem
      ↓
6. FECHA      top 3 do dia, nichos recorrentes e 1 oferta sazonal
```

A regra central é a **honestidade dos dados**: número, data, preço ou link que o agente não viu numa tela sai como **"não verificado"**. Se não houver 10 ofertas boas, ele entrega menos e explica o motivo.

### Nichos em foco

| Grupo | Exemplos |
|---|---|
| Educação | atividades pedagógicas, EJA, AEE |
| Dinâmicas | CAPS, psicólogos, catequese, RH |
| Artesanato | moldes de crochê e costura |
| Datas | kits sazonais |
| Organização e lazer | planners, jogos |

Formatos aceitos: **PDF, material editável e kit**.

### O que fica de fora

Cursos longos, mentorias, produtos físicos, apostas, renda extra, enriquecimento e promessas de cura.

## Requisitos

1. **Um agente de IA** que aceite instruções personalizadas (por exemplo OpenBot ou Claude Code).
2. **Acesso a navegador** pelo agente. Sem isso ele não consegue abrir anúncios, páginas e checkouts.
   - No Claude Code, isso pode ser a extensão Claude in Chrome ou um servidor MCP de navegador, como o Playwright.
3. **Internet** e, de preferência, um navegador com saída pelo Brasil. Fora do país, alguns checkouts mostram outra moeda.

A [Biblioteca de Anúncios da Meta](https://www.facebook.com/ads/library/) é pública. O custo de usar a skill é o do próprio agente ou modelo que você escolher.

## Instalação

### Opção A: OpenBot

1. Crie um agente novo com o nome **Lumina Miner**.
2. Abra o arquivo [`SKILL.md`](SKILL.md).
3. Copie tudo o que está **abaixo do cabeçalho** (depois do segundo `---`).
4. Cole nas instruções do agente e salve.
5. Ative o acesso ao navegador para esse agente.

### Opção B: Claude Code

**macOS e Linux**

```bash
git clone https://github.com/HROSHEY/Luminimoney---minerador-de-ofertas-.git ~/.claude/skills/lumina-miner
```

**Windows (PowerShell)**

```powershell
git clone https://github.com/HROSHEY/Luminimoney---minerador-de-ofertas-.git "$HOME\.claude\skills\lumina-miner"
```

Abra uma sessão nova do Claude Code e peça: `Use a skill lumina-miner e traga as 10 melhores ofertas do dia`.

Para atualizar depois:

```bash
git -C ~/.claude/skills/lumina-miner pull
```

### Opção C: qualquer outro agente

Cole o conteúdo do `SKILL.md` no campo de instruções (system prompt) de um agente que tenha navegador.

### Sem Git

No topo desta página, clique em **Code → Download ZIP**, extraia e use o `SKILL.md`.

## Primeiro uso

Comece pequeno, para conferir se o navegador está funcionando:

```
Traga 3 ofertas do nicho de atividades para EJA.
```

Confira os links das fichas. Se abrirem e o preço bater, peça a rodada completa:

```
Trazer as 10 melhores ofertas do dia
```

## Comandos

Não são comandos rígidos: escreva em linguagem normal. Estes funcionam bem:

| Você escreve | O agente faz |
|---|---|
| `Trazer as 10 melhores ofertas do dia` | rodada completa, com fechamento |
| `Mais desse nicho` | aprofunda o nicho da última oferta |
| `Próxima` | traz outra oferta |
| `Modelar oferta 3` | entrega público, promessa, mecanismo, entregáveis, preço, bump, upsell e 3 headlines |
| `Só kits sazonais para o próximo mês` | restringe a busca |
| `Confira de novo o preço da oferta 2` | reabre página e checkout |

## Critérios de aprovação

Uma oferta só entra com **pelo menos 2** destes sinais:

| Sinal | Por que importa |
|---|---|
| 10 ou mais anúncios ativos da oferta ou do anunciante | indica verba sendo colocada |
| Anúncios ativos há semanas ou meses | quem mantém no ar costuma estar testando ou escalando |
| Criativo duplicado várias vezes | padrão de quem amplia um anúncio que funcionou |
| Vários anunciantes com a mesma oferta | mostra procura no nicho |
| Página e checkout funcionando, preço na faixa | a oferta pode mesmo ser comprada |

> **Atenção:** anúncio ativo **não prova venda**. São *sinais de escala*, nunca faturamento.

## A ficha de cada oferta

O formato é este (os colchetes são preenchidos pelo agente com o que ele viu):

```
🔎 OFERTA [nº] — [Nome]

Nicho:               [...]
Público:             [...]
Promessa:            [...]
Entregável:          [...]
Preço e plataforma:  [...]
Bumps e upsells:     [...]
Sinais:              [nº de anúncios] · [mais antigo desde] · [duplicados]
Ângulo do criativo:  [...]
Links:               [Biblioteca] · [Página] · [Checkout]
Prints:              [...]
Ideia de modelagem:  [...]
Nota:                [1 a 5]
```

No fim da rodada vem o **fechamento**: top 3 do dia, nichos recorrentes e 1 oferta sazonal.

## Rotina diária

Se o seu agente permite agendar tarefas, crie uma rotina com a instrução:

```
Trazer as 10 melhores ofertas do dia
```

Escolha um horário em que você costuma analisar as ofertas e o seu fuso (por exemplo, `America/Sao_Paulo`). Guarde as fichas em um mesmo lugar: a skill pede para não repetir ofertas já entregues, e o agente só consegue cumprir isso se tiver acesso ao histórico.

## Como adaptar para o seu nicho

Edite o `SKILL.md`. Os pontos mais úteis:

| Quero mudar | Seção |
|---|---|
| Nichos, faixa de preço, país | **Escopo** |
| Termos de busca | **Mineração** |
| Rigor da seleção | **Aprovação** |
| Quantidade por dia | **Meta** |
| Campos da ficha | **Ficha de entrega** |

Exemplo para outro nicho, no lugar da linha de foco:

```
- Foco: materiais digitais prontos para [seu público]: [produto 1], [produto 2], [produto 3].
```

Se mudar o país, ajuste também idioma, moeda e faixa de preço.

## Do garimpo à sua oferta

1. **Escolha** uma oferta com nota alta em um nicho que você entende.
2. **Estude** a página, o checkout e os criativos: o que é prometido, para quem e por quanto.
3. **Peça** `Modelar oferta N`.
4. **Mude pelo menos 1 eixo:** comunicação, mecanismo, formato ou nicho. A skill trata a oferta como referência, não como molde para cópia.
5. **Crie o seu material** do zero.
6. **Teste** com orçamento pequeno antes de investir mais.

## Problemas comuns

| Problema | O que fazer |
|---|---|
| O agente diz que não consegue abrir sites | ative o acesso ao navegador |
| Preço aparece em euro ou dólar | o navegador está fora do Brasil; o preço deve sair como "não verificado". Confira você mesmo |
| Vieram menos de 10 ofertas | é esperado quando faltam ofertas aprovadas; leia o motivo informado |
| Ofertas repetidas | mantenha a mesma conversa ou entregue ao agente a lista do que já foi visto |
| Biblioteca pede login ou verificação | resolva manualmente no navegador e peça para continuar |
| Dado estranho na ficha | abra o link e confira; peça para o agente verificar de novo |

## Perguntas frequentes

**Preciso saber programar?**
Não. É copiar o texto e colar nas instruções do agente.

**Ele garante que a oferta vende?**
Não. Ele mostra sinais de que alguém está investindo em anúncio. A venda só você confirma testando.

**Posso usar o material que ele encontrar?**
Não. O material é de quem criou. Use como referência e produza o seu.

**Funciona para outros países?**
Funciona se você editar o escopo, o idioma e a moeda no `SKILL.md`.

**A skill acessa minhas contas?**
O texto da skill não pede senha, token nem dados seus. O que o agente consegue acessar depende das permissões que você der a ele.

## Aviso

- Confira sempre as informações antes de decidir investir. Agentes de IA podem errar.
- Respeite os termos de uso das plataformas, as leis de publicidade e os direitos autorais.
- Não há promessa de resultado ou faturamento.

---

**Lumina Miner** · Gostou? Deixe uma ⭐ no repositório, compartilhe com quem está começando e **siga [@lumina_company](https://www.instagram.com/lumina_company/)**.
