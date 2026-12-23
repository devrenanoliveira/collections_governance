# Governança da Cobrança — README Completo

## Conteúdo do Repositório

O projeto consiste em cinco arquivos principais, mais um conjunto de estudos avulsos que cresce com o tempo:

- **index.html**: O site com dez abas (Visão Geral, Política de Desconto, Régua de Cobrança, Governança de Assessorias, Fornecedores, Saúde Financeira, Estudos e Comparativos, Carga Serasa, Atualizar Dados, Mapa da Cobrança)
- **style.css**: Estilo visual consistente com o dashboard de resultados
- **data.json**: Fonte única dos dados — toda atualização passa por este arquivo
- **fluxo-whatsapp.html**: Página com fluxograma detalhado de atendimento via WhatsApp
- **calculadora-desconto.html**: Versão avulsa da Calculadora de Aprovação de Negociação (ver seção própria abaixo)
- **projeto-performance-rpe.html**: documento standalone do mapeamento de cobrança respondido ao parceiro (posição de 05/10/2026), exibido em `<iframe>` na aba **"Estudos e Comparativos"**, como o estudo "Projeto Performance - RPE" (entrada `projeto-performance-rpe` em `estudos` do `data.json`). É um arquivo único, com o mockup do mini app (WhatsApp Flows) embutido em base64 e botão "Gerar PDF"; não lê o `data.json`, então não se atualiza sozinho — regerar o arquivo e substituí-lo quando o conteúdo mudar
- **estudo-\*.html** (ex.: `estudo-smartnx-meta.html`, `estudo-salarial-curitiba.html`): estudos e comparativos avulsos, um arquivo por estudo (ver seção "Estudos e Comparativos Gerais" abaixo)

## Calculadora de Aprovação — Versão Avulsa

`calculadora-desconto.html` é a mesma calculadora da aba "Política de Desconto", mas exportada como um arquivo único e autônomo — sem depender do `index.html`, do `data.json` ou de conexão com a internet. Pode ser aberta com duplo clique e enviada para qualquer pessoa (assessoria, aprovador, etc.) sem dar acesso ao dashboard completo de governança.

Ela tem duas abas: **Calculadora** (uso do dia a dia — dias em atraso, parcelas, desconto proposto) e **Como funciona** (explica piso/teto e o escalonamento por número de parcelas, para quem não tem contexto do dashboard). Os parâmetros de política (margem e aperto) ficam num bloco recolhido "Parâmetros de política (avançado)", dentro da aba Calculadora, para não serem alterados sem querer.

**Importante**: os valores de piso/teto ficam embutidos no arquivo no momento da exportação — se a política de desconto mudar no `data.json`, este arquivo fica desatualizado até ser gerado de novo. Para regenerar, no console do navegador com o `index.html` aberto (ou pedindo para o Claude Code):

```js
const p = DATA.produtos.zon;
buildCalcHtml(p.desconto.anterior.oficial, p.desconto.anterior.agressiva, {produto: p.nome, ultimaAtualizacao: p.ultimaAtualizacao}, p.desconto.politicaVigente, campanhaParaCalculadora(p.desconto.campanhas));
```

O retorno é o HTML completo do arquivo — salve como `calculadora-desconto.html`.

## Estudos e Comparativos Gerais

A aba **"Estudos e Comparativos"** reúne análises pontuais de cenário e comparativos de custo que não fazem parte do ciclo mensal de governança (política de desconto, régua, assessorias, saúde financeira) — cada estudo é um documento HTML independente, com seu próprio design e sem dependência do `data.json`, exibido dentro da aba via `<iframe>` e alternado por um toggle.

Estudos atuais:

- **SmartNX × Novo Modelo Meta** (`estudo-smartnx-meta.html`): comparativo de custo de Atendimento e Cobrança diante do novo tarifário da Meta e da proposta da SmartNX.
- **Estudo Salarial — Curitiba** (`estudo-salarial-curitiba.html`): bases salariais de referência para Operador de Call Center e Operador de Cobrança, jornadas de 6h e 8h.
- **Estudo de Recuperação de Perdas 2027 (não considerar)** (`estudo-meta-perdas-2027.html`, aba dentro do Mapa de Metas Anuais desde 23/12/2026): confronto entre a meta do diretor para recuperação de perdas (Pós-Prejuízo, faixas H–J) e a projeção construída a partir do histórico real de pagamento, para embasar a meta de PLR de 2027.
- **Portal próprio × Fornecedor** (`estudo-portal-proprio-x-fornecedor.html`, 21/10/2026): comparativo de custo (3 anos), prazo e escopo entre manter o portal de autonegociação interno e contratar o Acordo Online. Está no repositório público com valores em R$ por autorização explícita do Renan; fonte em `Portal de Autonegociação - RGOSoluções/docs/comparativo-portal-proprio-x-fornecedor.html` (recopiar ao mudar lá). Decisão do portal pendente: Acordo Online em stand-by.
- **Mapa de Metas Anuais** (`mapa-metas-anuais.html`): aba Metas 2027 (espelho do #KPI, gerada por `gerar_mapa_metas.py` na pasta do Motor) e aba Rascunho das Metas 2027.
- **Rascunho das Metas 2027** (`mapa-metas-rascunho.html`): plano de metas 2027 da cobrança (pesos, meta mensal de prejuízo, teto de IEC por trimestre, internalização, eficiência por faixa). Cópia estática de `Plano_Metas_2027_Cobranca.html`, gerado por `gerar_plano_metas_2027.py` na pasta do Motor (fonte única; regerar e recopiar). Dados de 2026 na posição de 08/10/2026. Publicado com valores em R$ no repositório público por decisão do usuário (13/10/2026); custo = IEC da aba Saúde Financeira

### Adicionar Novo Estudo

1. Criar o arquivo `estudo-<nome>.html` na raiz do repositório — precisa ser autocontido (CSS/JS inline, sem depender de `index.html`, `data.json` ou `style.css`) para funcionar tanto dentro do iframe quanto aberto sozinho.
2. No `data.json`, dentro de `produtos.<id>.estudos`, adicionar um item novo: `id` (único), `titulo` (aparece no toggle), `descricao`, `arquivo` (nome do arquivo do passo 1) e `data`. Estudo com valores internos em R$ não vai como arquivo (o site é público): usar `url` (artefato Claude) no lugar de `arquivo`, e a aba mostra um cartão com link em vez do iframe.
3. Publicar os dois arquivos — o estudo aparece automaticamente como um novo toggle na aba.

## Publicação Inicial

1. Criar repositório no GitHub (público para GitHub Pages gratuito)
2. Fazer upload dos arquivos do projeto para a raiz
3. Em Settings → Pages, selecionar branch `main` e pasta `/ (root)`
4. Aguardar alguns minutos; o site fica disponível em `https://SEU-USUARIO.github.io/NOME-DO-REPO/`

## Atualizações Rotineiras

Editar o arquivo `data.json` diretamente no GitHub:

1. Abrir `data.json` e clicar no ícone de lápis
2. Alterar o trecho necessário (novo mês, faixa de desconto, fornecedor)
3. Fazer commit
4. Recarregar o site após ~1 minuto

Para atualizações de Saúde Financeira, usar a aba **"Atualizar Dados"** do próprio site, que calcula o IEC e gera o JSON pronto.

## Testes Locais

Não abrir `index.html` com duplo clique — o navegador bloqueia `data.json` por segurança. Em vez disso, na pasta do projeto, executar:

```
python -m http.server 8000
```

Acessar `http://localhost:8000`. Após publicação no GitHub Pages, funciona normalmente via HTTPS.

## Suporte a Múltiplos Produtos

O site detecta automaticamente todos os produtos em `data.json` e exibe um seletor. Cada produto tem as mesmas dez abas e governança independente (a aba Carga Serasa é estática e igual para todos).

O segundo produto do seletor é o **Condor PJ** (carteira PJ, cobrada pelo Serasa Limpa Nome), com política de desconto em tabela única, só a régua atual e uma assessoria única; os formatos simplificados estão descritos no CLAUDE.md.

### Adicionar Novo Produto

1. Abrir `data.json` e localizar a chave `"produtos"`
2. Copiar um bloco completo existente (ex: `"zon"`)
3. Colar como novo item com id único (ex: `"produtob"`)
4. Alterar o campo `"nome"` para o nome real
5. Preencher as seções ou deixar como `null`/`[]` se não estiverem prontas
6. Opcionalmente, atualizar `"produtoPadrao"` para definir qual abre por padrão

## Estrutura do data.json

Cada produto contém:

- **nome**: Identificação no seletor e cabeçalho
- **desconto**: Processo, `politicaVigente` (política vigente desde 02/11/2026: piso e exceção por faixa), `anterior` (histórico da política vigente até 01/11/2026: tabelas `oficial` e `agressiva`) e `campanhas` (campanhas pontuais de desconto com vigência, tabela e regras; 5º botão da aba; campos opcionais `nomeCurto`, `parcelado7a12`, `encargos`, `rotuloVigente`, `notaTabela`, `regraCalc` — ver CLAUDE.md; a calculadora aceita várias campanhas e escolhe pela data), `serasaLimpaNome` (05/11/2026: como a política foi traduzida para a carteira "Z-ON card" no Serasa, com `status`, `descricao`, `parametros{titulo,itens[]}`, `faixas[{diasDe,diasAte,principal,encargos,serasa}]` e `notas[]`; 6º botão da aba), e a aba **Carga Serasa** (módulo que gera a carga para o Serasa Limpa Nome (converte um CSV de dívidas para o layout de inclusão ou de exclusão do Serasa, no navegador, sem enviar nada; ver CLAUDE.md)), `quebraAcordo` (política de quebra de acordo: prazo, juros ao dia e multa após o vencimento, antes e depois da vigência de 21/10/2026; 4º botão da aba) e `parcelamento` (política de parcelamento por quantidade de parcelas — taxa de operação e % de entrada —, vigente desde 09/10/2026, com a política anterior em `anterior`; aparece no 3º botão da aba), `tabelaUnica` (formato simplificado do Condor PJ: desconto só à vista numa única tabela, `vigenciaInicio`, `colunaRotulo`, `faixas[]` e `parametros{titulo,itens[]}` da carteira no Serasa; some os toggles e a calculadora)
- **regua.recursosDigitais**: Links de referência (fluxogramas, quadros); `url: null` exibe "Em breve"
- **regua.atual e regua.desejada**: Etapas, dias, ações, responsáveis e ferramentas; a desejada tem `internaAte`/`internaNota` (fase interna 05 a 65 dias) e `situacao` (frase do banner "Em implantação" da Visão Geral); `desejada: null` mostra só a atual (Condor PJ)
- **assessorias**: Metas, comissão base, estrutura concorrencial (só contexto), portfolioVigente (share por assessoria, com `vigenciaInicio`; vigente desde 01/10/2026), perdeGanha (regra de redistribuição trimestral), premiacao (mensal/trimestral + bônus de prejuízo + forma de pagamento + governancaRepasse), rituais, contatos (lista de `{nome, voz, vozNota, whatsapp[{rotulo,numero}], email, portal{url,nota}}` por assessoria; voz/e-mail `null` mostram "sem 0800"/"Não possui"; o botão some se a chave não existir). A aba tem 5 toggles — Metas & Comissão / Share & Redistribuição / Premiação & Bônus / Rituais de Gestão / Contatos — todo renderizado nativamente (não há mais `regulamento.html`/iframe desde 22/09/2026: o conteúdo virou parte do `data.json`/`index.html` pra ganhar dark mode e fonte consistentes com o resto do dashboard)
- **assessorias.pendente** (opcional, texto): o que falta para a Governança de Assessorias ficar completa; aparece no banner "Em implantação" da Visão Geral e torna o selo da aba verde ("no ar") — remover a chave quando concluir (hoje: política de comissionamento indireto, após o Serasa Limpa Nome). **assessorias.simples** (Condor PJ): `status`, `objetivo`, `modelo`, `comissao[]`, `share`, `premiacao`, `rituais` no lugar das 5 vistas.
- **fornecedores**: Nome, categoria, papel (resumo curto), status (ativo, em_implantacao ou stand_by), topicos opcional (lista de {label, valor} exibida como bullets no card — quando ausente, o card cai de volta pro texto corrido de "papel")
- **saudeFinanceira**: Meta IEC, linhas de investimento, meses com investimento, recuperação e IEC
- **desenhoFuturo**: modelo-alvo de quem atua em cada faixa (`titulo`, `descricao`, `faixas[]`, `atores[]` de `{nome, tipo, cor, inicial:[colIni,colFim], expansao:[colIni,colFim]|null, obs}`, colunas 1-based sobre `faixas`; `shareRecuperacao[]` (% do total recuperado por coluna) e `recuperacaoMediaMensal[]` (R$) (uma por coluna, mostrados no cabeçalho; são da FAIXA, não atribuídos ao fornecedor), com base e data em `notaResultado`; valores copiados do #KPI, não se atualizam sozinhos). Aparece no toggle "Desenho futuro" da aba Fornecedores (some se a chave não existir): barra cheia = atuação inicial, tracejada = expansão (fase 2)
- **estudos**: Lista de estudos avulsos — id, titulo, descricao, arquivo (o HTML standalone) ou url (estudo externo, abre em nova aba) e data; `destaque: true` (opcional) pinta o botão em âmbar com ★ — a ordem do toggle é a da lista

Novos itens (fornecedores, meses, faixas, produtos, estudos) podem ser adicionados copiando estruturas existentes sem modificar código.

## Aba Saúde Financeira — Seletor de Mês de Referência

Ao lado do título da aba há um seletor **"Mês de referência"**, populado automaticamente com todos os meses cadastrados em `saudeFinanceira.meses` do produto atual. Por padrão ele abre no mês mais recente, mas pode ser trocado para qualquer mês do histórico.

Trocar o mês recalcula dinamicamente:

- Os 4 cards de KPI no topo (IEC do mês, Meta de IEC, Investimento e Recuperação do mês)
- O comparativo "vs. mês anterior" no card de IEC, que passa a comparar com o mês imediatamente anterior ao selecionado
- O destaque visual (coluna em azul claro) na tabela "Investimento por linha, por mês", marcando a coluna do mês escolhido

Os gráficos de tendência (IEC mensal vs. meta e Investimento vs. Recuperação) continuam mostrando sempre a série histórica completa, independentemente do mês selecionado — o seletor afeta apenas os cards e o destaque da tabela.
