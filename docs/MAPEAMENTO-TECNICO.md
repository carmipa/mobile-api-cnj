# 🗺️ Mapeamento Técnico — Mobile API CNJ

> Documento de engenharia: o que este software **é**, o que **existe** dentro dele e como cada
> peça funciona. Levantado por leitura integral do código em **03/12/2026**, sobre o commit
> `adcd0ee` (`main`, limpo e alinhado com `origin/main`).
>
> Regra deste documento: **nada é afirmado sem o arquivo e a linha**. Onde não houve medição, está
> escrito `Não comprovado`.

---

## 1. 🎯 O que este software é

**Mobile API CNJ** é um aplicativo **Android/iOS/Web** escrito em **React Native + Expo** que
consulta a **API Pública do DataJud**, o repositório nacional de dados processuais mantido pelo
**Conselho Nacional de Justiça (CNJ)**.

O que ele entrega, em uma frase: **a pessoa digita os dígitos do número unificado de um processo,
escolhe o tribunal, e recebe na tela a ficha processual completa** — classe, assunto, órgão
julgador, valor da causa, nível de sigilo, partes com advogados e as movimentações — podendo
**favoritar**, **compartilhar como texto** e **gerar um relatório em PDF**.

### 1.1 O que ele representa como projeto

| Dimensão | O que é |
| --- | --- |
| 🎓 **Origem acadêmica** | Checkpoint 2 da disciplina de Mobile Application Development (FIAP). Data de apresentação gravada no código: **25 de abril de 2025** (`src/screens/GroupInfoScreen.js:55`) |
| 👥 **Autoria** | Três integrantes, com RM e GitHub declarados em `src/screens/GroupInfoScreen.js:33-52`: Amanda Mesquita Cirino Da Silva (RM559177), Journey Tiago Lopes Ferreira (RM556071), Paulo André Carminati (RM557881) |
| ⚖️ **Domínio** | Dado judicial público brasileiro — **91 tribunais**, 6 ramos da Justiça |
| 📦 **Entregável real** | APK assinado de **79 MB** (`cp2-api/application-a1ef89ed-….apk`), vídeo de apresentação de **32 MB** e QR code de instalação |
| 🌐 **Visibilidade** | Repositório **público** no GitHub (`carmipa/mobile-api-cnj`), criado em 22/01/2026, último envio em 08/10/2026 |

### 1.2 O que ele deliberadamente **não** faz

O app **não busca processo por nome de pessoa**, e isso é uma decisão declarada, não uma lacuna.
A tela `src/screens/InfoScreen.js:29-49` explica ao usuário que a API do DataJud não oferece esse
tipo de consulta e remete à **LGPD** como fundamento, oferecendo dois botões para os portais
oficiais do CNJ. É uma escolha de projeto alinhada ao que a fonte de dados permite.

---

## 2. 📏 Inventário medido

**103 arquivos** fora do `.git`. Linhas de código efetivas, excluindo `package-lock.json`:

| Conjunto | Linhas | Observação |
| --- | --- | --- |
| Geração em produção (`src/` + `App.js` + `index.js`) | **1.906** | 12 arquivos |
| Geração `beta/` sem a tabela de classes | **2.182** | 13 arquivos |
| Tabela de classes do CNJ (`beta/src/data/classesData.js`) | **24.648** | 3.521 classes processuais |
| Esteira de CI/CD (4 workflows) | **887** | `.github/workflows/` |
| Documentação de governança (`.github/*.md`) | **750** | código de conduta, contribuição, segurança, templates |
| `README.md` | **846** | documentação de produto |

Binários e mídia: APK 79 MB · vídeo 32 MB · `icon.png` 795 KB · `assets/julgamento2.png` 886 KB
(imagem de fundo da tela inicial) · QR code 246 KB.

---

## 3. 🧬 O fato estrutural mais importante: três gerações convivem

O repositório não contém um app — contém **três**, em estados diferentes de vida. Quem abre o
projeto sem saber disso edita o arquivo errado.

| Geração | Caminho | Estado | Tem o quê |
| --- | --- | --- | --- |
| ✅ **Produção** | `src/` | **Viva e completa** | Busca por número, Favoritos, histórico, PDF, compartilhar |
| 🟡 **Beta** | `beta/src/` | **Viva, divergente** | Busca por número, **Busca por filtro**, **Busca STF**, tabela de 3.521 classes — **sem** Favoritos e **sem** PDF |
| 🔴 **Esqueleto CP2** | `cp2-api/cp2-api-cnj/` | **Morta — não inicia** | `App.js`, `index.js`, `package.json`, `assets`. **Falta a pasta `src/` inteira** |

### 3.1 Prova de que a terceira geração está morta

`cp2-api/cp2-api-cnj/App.js:2-3` importa `./src/routes` e `./src/context/ThemeContext`.
Medição do diretório: `ls cp2-api/cp2-api-cnj/src` → **`No such file or directory`**.
O `App.js` é byte a byte idêntico ao da raiz, mas o código que ele importa não foi copiado.
**Consequência:** essa pasta quebra no primeiro `import`. Serve como arquivo histórico da entrega
(ela guarda o APK e o vídeo), não como projeto executável.

### 3.2 Onde raiz e beta divergem

Medido por `diff` arquivo a arquivo:

| Arquivo | Divergência (linhas) |
| --- | --- |
| `context/ThemeContext.js` | **idêntico** |
| `data/tribunaisData.js` | **idêntico** |
| `routes/index.js` | **idêntico** |
| `screens/Home.js` | **idêntico** |
| `screens/InfoScreen.js` | **idêntico** |
| `screens/GroupInfoScreen.js` | **idêntico** |
| `screens/Api.js` | 757 |
| `screens/ComoUsar.js` | 261 |
| `routes/tabs.routes.js` | 118 (reescrito) |
| `routes/drawer.routes.js` | 69 |

---

## 4. 🏗️ Arquitetura da geração em produção, camada a camada

```
index.js                        registerRootComponent(App)
  └── App.js                    ThemeProvider + StatusBar + Routes
        └── src/routes/index.js NavigationContainer (tema do sistema)
              └── drawer.routes.js   Drawer = navegador RAIZ (6 entradas)
                    └── tabs.routes.js   Tabs = conteúdo da 1ª entrada (6 abas)
                          └── screens/*  telas
```

### 4.1 🚪 Entrada — `index.js` (8 linhas) e `App.js` (18 linhas)

`index.js` chama `registerRootComponent(App)` do Expo, que registra o componente e garante que o
app suba igual no Expo Go e em build nativo. `App.js` monta três coisas, nesta ordem:
`ThemeProvider` (contexto de tema) → `StatusBar` fixa em `style="light"` com fundo `#201E20` →
`Routes`. Importa `react-native-gesture-handler` no topo, exigência do Drawer.

> ⚠️ **Nota:** a `StatusBar` está **fixa em claro**, independente do tema escolhido
> (`App.js:13`). No tema claro o contraste da barra de status fica invertido em relação ao resto
> da interface.

### 4.2 🎨 Tema — `src/context/ThemeContext.js` (57 linhas)

Implementa o padrão Context + hook, com **três estados de preferência** e **dois temas efetivos**:

| Peça | Linha | O que faz |
| --- | --- | --- |
| `deviceScheme` | 11 | lê o tema do sistema operacional via `useColorScheme()` |
| `themePreference` | 15 | preferência do usuário: `auto` \| `light` \| `dark`; nasce em `auto` |
| `currentTheme` | 20-25 | `useMemo` que resolve o tema real; se `auto`, usa o do aparelho, com `light` como rede de proteção para não devolver `null` |
| `cycleTheme` | 29-33 | cicla `auto → dark → light → auto` |
| `contextValue` | 39-44 | `useMemo` expondo `theme`, `currentTheme`, `setTheme`, `cycleTheme` |
| `useThemeContext` | 55 | hook de consumo, usado por **todas** as telas |

**Invariante que ele garante:** `currentTheme` nunca é `null` — sempre `'light'` ou `'dark'`.
É isso que permite a todas as telas fazerem `isDark = currentTheme === 'dark'` sem checagem extra.

> 🔴 **Lacuna declarada:** a preferência de tema **não é persistida**. Não há `AsyncStorage` no
> `ThemeContext`; ao fechar o app, a escolha volta para `auto`. Medido: `grep AsyncStorage` no
> arquivo → 0 ocorrências.
>
> 🟡 **Observação:** `cycleTheme` entra no array de dependências do `useMemo` (linha 44) sem ser
> estabilizada por `useCallback`; é recriada a cada render, o que anula o ganho do `useMemo`.

### 4.3 🧭 Navegação — dois navegadores encaixados

**`src/routes/index.js` (17 linhas):** cria o `NavigationContainer` e aplica `DarkTheme` ou
`DefaultTheme` do React Navigation conforme o tema **do sistema** (`useColorScheme`, linha 9) —
e não conforme o `ThemeContext`. Por isso o tema do *chrome* da navegação e o tema das *telas*
podem discordar quando o usuário troca a preferência manualmente.

**`src/routes/drawer.routes.js` (96 linhas)** — menu lateral, 6 entradas:

| # | Rota | Componente | Rótulo no menu | Ícone |
| --- | --- | --- | --- | --- |
| 1 | `MainTabs` | `BottomTabRoutes` | Principal (Abas) | `grid` |
| 2 | `ApiDrawer` | `Api` | Busca Processo (Direto) | `search` |
| 3 | `FavoritosDrawer` | `FavoritosScreen` | Processos Favoritos | `star-outline` |
| 4 | `HowToUseDrawer` | `ComoUsar` | Como Usar | `help-circle` |
| 5 | `InfoApiDrawer` | `InfoScreen` | Sobre a API DataJud | `info` |
| 6 | `GroupInfoDrawer` | `GroupInfoScreen` | Equipe e Projeto | `users` |

A entrada 1 tem um `listener` (linha 49) que intercepta o toque, chama `e.preventDefault()` e
navega explicitamente para `MainTabs → HomeTab` — garantindo que clicar em "Principal" sempre
volte para a Home, e não para a última aba aberta.

**`src/routes/tabs.routes.js` (118 linhas)** — barra inferior, 6 abas:

| # | Rota | Componente | Rótulo | Ícone |
| --- | --- | --- | --- | --- |
| 1 | `HomeTab` | `Home` | Início | `home` (Feather) |
| 2 | `ApiTab` | `Api` | Nº Processo | `search` (Feather) |
| 3 | `FavoritosTab` | `FavoritosScreen` | Favoritos | `star`/`star-outline` (Ionicons) |
| 4 | `ComoUsarTab` | `ComoUsar` | Como Usar | `help-circle` (Feather) |
| 5 | `InfoApiTab` | `InfoScreen` | Info API | `info` (Feather) |
| 6 | `GroupInfoTab` | `GroupInfoScreen` | Sobre | `users` (Feather) |

A função `tabBarIcon` (linhas 44-68) resolve a família de ícones por rota e **aumenta o ícone em
1 px quando a aba está focada** (linha 47); a aba de Favoritos é a única que troca de família
(Ionicons) e de glifo (`star` preenchida quando focada).

> 🟡 **Consequência arquitetural medida:** `Api`, `FavoritosScreen`, `ComoUsar`, `InfoScreen` e
> `GroupInfoScreen` estão registradas **duas vezes** — uma no Drawer e uma nas Tabs. São
> **instâncias independentes, com estado independente**. Um processo favoritado dentro de `ApiTab`
> não aparece com a estrela preenchida em `ApiDrawer` enquanto essa instância não remontar, porque
> `Api` carrega os favoritos só na montagem (`useEffect` com array vazio, `Api.js:22-46`).
> `FavoritosScreen` não sofre disso: usa `useFocusEffect` (`FavoritosScreen.js:40-50`) e recarrega
> a cada foco.

### 4.4 📚 Dados de referência — `src/data/tribunaisData.js` (111 linhas)

Duas listas exportadas, sem lógica:

- **`tiposJustica`** (linhas 4-11): 6 ramos — Tribunais Superiores, Federal, Estadual, Trabalho,
  Eleitoral, Militar.
- **`tribunais`** (linhas 13-112): **92 entradas = 91 tribunais + 1 item placeholder**
  (`url: ''`, usado como rótulo "Selecione um tribunal"). Cada item é `{ nome, url, tipo }`, onde
  `url` é o **alias da API do DataJud** (ex.: `api_publica_tjsp`) e `tipo` liga o tribunal ao ramo,
  permitindo o filtro em cascata da tela de busca.

Distribuição medida por `grep "tipo: '<ramo>'"`, somando exatamente 91:

| Ramo | Tribunais |
| --- | --- |
| Superior | 4 (TST, TSE, STJ, TSM) |
| Federal | 6 (TRF1 a TRF6) |
| Estadual | 27 |
| Trabalho | 24 (TRT1 a TRT24) |
| Eleitoral | 27 |
| Militar | 3 (TJM-MG, TJM-RS, TJM-SP) |

> 🟡 **Nota factual:** o **STF não está nesta lista** — e não está por um motivo real: o Supremo
> não integra a base do DataJud do CNJ. A geração `beta` tenta alcançá-lo por um alias inventado;
> ver §8.3.

---

## 5. 🔍 A tela de busca — `src/screens/Api.js` (348 linhas), peça central

É a única tela do app que fala com a rede. Mapa completo.

### 5.1 Estado (11 variáveis, linhas 19-29)

| Estado | Papel |
| --- | --- |
| `input` | dígitos do número do processo |
| `dados` | array de *hits* devolvidos pela API |
| `carregando` | trava a interface durante a requisição |
| `tipoJusticaSelecionado` | ramo escolhido no 1º seletor |
| `tribunaisFiltrados` | lista derivada do ramo, alimenta o 2º seletor |
| `tribunalSelecionado` | alias da API do tribunal escolhido |
| `ultimaPaginacao` | cursor `sort` do último item, para paginar |
| `historico` | últimas 10 buscas |
| `historicoSelecionadoId` | item escolhido no seletor de histórico |
| `favoritos` | lista de processos favoritados |

### 5.2 Ciclo de vida (dois efeitos)

**Efeito 1 — carga inicial (linhas 22-46).** Lê as duas chaves do `AsyncStorage` em blocos `try`
**separados**, de modo que uma chave corrompida não impede a outra de carregar. Falha é registrada
no console; os alertas ao usuário estão comentados de propósito, para não empilhar pop-ups na
abertura.

**Efeito 2 — vindo dos Favoritos (linhas 49-79).** Quando a tela recebe `route.params` com
`processo` e `tribunal`:

1. descobre o ramo a partir do alias (`tribunais.find`, linha 55);
2. preenche `input`, ramo, lista filtrada e tribunal;
3. limpa resultados anteriores e fecha o teclado;
4. **apaga os parâmetros da rota** com `navigation.setParams({ processo: undefined, tribunal: undefined })` (linha 73) — proteção contra reexecução ao voltar para a tela;
5. avisa o usuário por `Alert` e **não busca sozinho**: espera a confirmação.

> ✅ **Decisão de boa engenharia:** não disparar a requisição automaticamente. Evita consumo de
> API por navegação acidental e deixa a ação explícita.

### 5.3 Funções, uma a uma

| Função | Linhas | O que faz |
| --- | --- | --- |
| `limparTela` | 83 | zera input, resultados, seletores, paginação e histórico selecionado. **Preserva os favoritos** — comentado explicitamente no código |
| `formatarData` | 84 | `ISO → pt-BR` com `timeZone: 'UTC'`; devolve a string crua se a data for inválida, nunca `Invalid Date` |
| `limparInput` | 85 | limpa só o campo de texto (botão ✕) |
| `salvarNoHistorico` | 88 | grava a busca com teto de **10 itens** (`slice(0, 10)`); **ignora** repetição imediata do mesmo par número+tribunal; **remove duplicata antiga** antes de inserir no topo. Id = `numero-tribunal-timestamp` |
| `toggleFavorito` | 92-163 | liga/desliga o favorito; id = `numero-tribunalUrl` |
| `buscarDados` | 166 | a requisição; ver §5.4 |
| `onShareTexto` | 169 | monta um relatório em texto puro e abre o `Share` nativo |
| `handleGeneratePdf` | 172 | delega ao `pdfService`, controlando `carregando` e capturando erro |
| `handleHistoricoSelect` | 176 | repõe número, ramo e tribunal de uma busca anterior |
| `getThemedStyles` | 322-349 | 19 constantes de cor derivadas de `isDark` (linha 323, 1.019 caracteres) e o `StyleSheet` |

### 5.4 🌐 `buscarDados` — o contrato com o DataJud (linha 166)

```
POST https://api-publica.datajud.cnj.jus.br/{alias_do_tribunal}/_search
Authorization: APIKey <chave pública do CNJ>
Content-Type: application/json
timeout: 30.000 ms
```

Corpo da consulta — é **Elasticsearch**, não REST convencional:

```json
{
  "size": 10,
  "query": { "match": { "numeroProcesso": "<20 dígitos>" } },
  "sort": [ { "@timestamp": { "order": "asc" } } ]
}
```

**Paginação por cursor:** quando `paginando` é verdadeiro, acrescenta `search_after` com o valor
`sort` do último item recebido. É a forma correta de paginar no Elasticsearch em profundidade —
melhor que `from/size`, que degrada.

**Ordem das validações, antes de qualquer rede:** teclado fecha → `input` vazio reprova →
tribunal não escolhido reprova → só então grava histórico (apenas na busca inicial, não na
paginação) e liga `carregando`.

**Tratamento de erro em três ramos** (`catch`): `erro.response` (a API respondeu com status de
erro → mostra o status), `erro.request` (não houve resposta → "Sem resposta do servidor/timeout"),
e o caso restante (mensagem do erro). O `finally` sempre desliga `carregando`.

> ✅ **Falha fechada:** em qualquer erro, `dados` e `ultimaPaginacao` são zerados — a tela não fica
> com resultado velho de uma busca que falhou.
>
> 🟡 **Lacuna:** **não há tratamento específico de `429`** (limite de requisições). Como a chave é
> pública e compartilhada por todos os consumidores do DataJud, o estouro de limite é um erro
> provável em uso real, e hoje ele chega ao usuário como um "Status: 429" cru.

### 5.5 ⭐ `toggleFavorito` — o ciclo completo (linhas 92-163)

1. Extrai `numeroProcesso` e `tribunal` do `_source` do *hit*.
2. Tenta descobrir o alias do tribunal cruzando o texto devolvido pela API com a lista local
   (linhas 99-102).
3. **Se não achar, cai para `tribunalSelecionado`** — o valor do seletor no momento da busca
   (linha 104). É esse *fallback* que faz o fluxo funcionar na prática.
4. Guarda de entrada (linhas 106-110): sem número **ou** sem alias, **aborta com alerta** e não
   grava nada.
5. Monta o id `numero-alias`, procura na lista, **remove se existe, acrescenta se não existe**.
6. Grava no `AsyncStorage` e **só então** atualiza o estado, com alerta de confirmação.

> ✅ **Falha fechada confirmada:** a guarda do passo 4 impede favorito órfão (sem tribunal), que
> seria impossível de rebuscar depois.

### 5.6 💾 Persistência — duas chaves no `AsyncStorage`

| Chave | Conteúdo | Teto | Escrita |
| --- | --- | --- | --- |
| `@searchHistory` | `{ id, numero, tribunalUrl, tribunalNome, timestamp }` | **10** | `Api.js:88` |
| `@favoriteProcesses` | `{ id, numero, tribunalUrl, tribunalNome, timestamp }` | **sem teto** | `Api.js:155`, `FavoritosScreen.js:67` |

O teto de favoritos existe comentado no código (`Api.js:149`) e **não está ligado**. Em uso normal
isso é inofensivo; é dado pequeno e local.

### 5.7 🖼️ Interface da tela (linhas 179-316)

Tudo vive dentro de **um único `FlatList`**, com o formulário no `ListHeaderComponent` — padrão
correto em React Native para evitar o aviso de `VirtualizedList` dentro de `ScrollView`.

- **Seletor 1 — Tipo de Justiça** (linha 189): ao mudar, refiltra os tribunais, **zera** o tribunal
  escolhido e descarta resultados.
- **Seletor 2 — Tribunal** (linhas 193-197): só aparece depois do ramo; `enabled` apenas se houver
  mais de um item.
- **Campo numérico** (linha 199): `onChangeText` aplica `replace(/[^0-9]/g, '')` — **impede
  qualquer caractere não numérico na origem** — com `maxLength={20}`, teclado numérico e
  `onSubmitEditing` disparando a busca. Botão ✕ aparece só quando há texto e não está carregando.
- **Seletor 3 — Histórico** (linhas 202-213): "Últimas 10 Buscas", com o nome do tribunal cortado
  em 35 caracteres mais reticências.
- **Botão Buscar** (linha 214): desabilitado se carregando, ou sem tribunal, ou sem texto, **ou com
  menos de 7 dígitos**.
- **Botão Nova Pesquisa** (linhas 217-219): só com resultados na tela.
- **Rodapé** (linhas 283-310): "Carregar mais" (só se houver cursor de paginação) e os dois botões
  de saída — "Resultado" (texto) e "Gerar PDF".

### 5.8 📋 Campos do DataJud que o app lê e exibe

O `renderItem` (linhas 226-280) e as duas rotinas de exportação leem o mesmo conjunto, sempre com
**cadeia de alternativas** porque o formato varia entre tribunais (`d.X || d.dadosBasicos.X`):

| Campo exibido | Origem no JSON | Tratamento |
| --- | --- | --- |
| 📄 Número | `_source.numeroProcesso` | — |
| 🏛️ Tribunal / Grau | `_source.tribunal`, `_source.grau` | — |
| 🔒 Sigilo | `dadosBasicos.nivelSigilo` ou `_source.nivelSigilo` | traduzido por mapa de 6 níveis: Público, Segredo de Justiça, Sigilo Mínimo, Médio, Intenso, Absoluto |
| 🏷️ Classe | `_source.classe.{codigo,nome}` | código entre parênteses |
| 📍 Órgão julgador | `_source.orgaoJulgador.nome` ou `dadosBasicos.orgaoJulgador.nome` | com código |
| 📅 Ajuizamento | `_source.dataAjuizamento` | `toLocaleDateString('pt-BR', UTC)` |
| 💰 Valor da causa | `dadosBasicos.valorCausa` ou `_source.valorCausa` | moeda BRL; só formata se for número |
| 💲 Custas | `dadosBasicos.custasRecolhidas` | moeda BRL; linha **omitida** se ausente |
| 🚩 Prioridades | `dadosBasicos.tipoPrioridade` | array ou string |
| 💻 Juízo 100% digital | `dadosBasicos.juizo100Digital` | só exibe se for booleano explícito |
| 🧾 Assuntos | `_source.assuntos` ou `dadosBasicos.assuntos` | `nome (codigo)`, separados por barra vertical |
| 👤 Partes | `_source.partes` ou `dadosBasicos.polo[].parte[]` | polo, tipo de pessoa, documento e **advogados com inscrição na OAB** |
| 🗂️ Movimentações | `_source.movimentos` ou `_source.movimento` | **limitado às 15 primeiras**, com código, data, descrição e complementos tabelados |

**Mapa de sigilo** (`Api.js:240`) e **teto de 15 movimentos** (`Api.js:239`) são repetidos em três
lugares — tela, texto e PDF. Ver §10, item 14.

Todos os blocos de texto são `selectable={true}`: o usuário pode copiar qualquer dado da ficha.

---

## 6. 📄 Serviço de PDF — `src/utils/pdfService.js` (183 linhas)

Função única exportada: `generateAndSharePdfReport(processosData, numeroBuscado, isDarkTheme)`.

**Três etapas, explícitas no código:**

1. **Gerar HTML** (linhas 19-158) — monta um documento completo com `<style>` embutido, cujas
   cores **acompanham o tema do app** (interpolação de `isDarkTheme` em 9 pontos). Cada processo
   vira um `div.processo-item` com borda azul à esquerda; reaplica o mapa de sigilo, a formatação
   de moeda, as partes e as 15 movimentações, com a marca `... (mais movimentos omitidos)` quando
   houver corte.
2. **Converter** (linhas 162-165) — `Print.printToFileAsync({ html, base64: false })`, que grava um
   arquivo e devolve o `uri`.
3. **Compartilhar** (linhas 169-177) — verifica `Sharing.isAvailableAsync()` **antes** de tentar, e
   compartilha com `mimeType: 'application/pdf'` e `UTI: 'com.adobe.pdf'` para o iOS reconhecer o
   tipo.

**Guardas:** array vazio ou nulo sai com alerta e **sem** gerar arquivo (linhas 10-13);
indisponibilidade de compartilhamento é avisada em vez de estourar (linhas 169-172); `try/catch`
geral com a mensagem do erro (linhas 179-182).

> ✅ **Verificação de fronteira:** o serviço alcança a **última transformação** — grava o arquivo em
> disco e o entrega ao sistema. Não para na geração da string.
>
> 🔴 **Defeito real de robustez:** os dados da API são interpolados **crus** no HTML, sem escape de
> `&`, `<` e `>`. Um nome de parte ou uma descrição de movimento que contenha `<` quebra a
> marcação do relatório. Não é vetor de ataque relevante (o HTML é renderizado localmente, em
> arquivo, pela própria biblioteca de impressão), mas **corrompe o PDF** quando acontece.

---

## 7. 🖥️ As telas restantes

### 7.1 `src/screens/Home.js` (152 linhas)

Tela de entrada. `ImageBackground` com `assets/julgamento2.png`, `overlay` preto a 50% para
garantir leitura do texto, cabeçalho com ícone `briefcase` 48 px, título "Consulta processual" e um
único botão de ação — "Buscar por Número do Processo" — que navega para `ApiTab` (linha 28).
Tem `onError` no `ImageBackground` (linha 36) registrando falha de carregamento da imagem.
O comentário das linhas 148-152 documenta uma correção já feita: a função de estilos passou a
devolver **apenas** o objeto do `StyleSheet`, sem cores soltas misturadas.

### 7.2 `src/screens/FavoritosScreen.js` (175 linhas)

Lista os favoritos **ordenados do mais recente para o mais antigo** (`sort` por `timestamp`,
linha 24). Recarrega a cada foco via `useFocusEffect` (linhas 40-50). Cada item mostra número,
nome do tribunal e data de inclusão, com dois botões: 🔍 rebuscar (navega para `ApiDrawer` passando
`processo` e `tribunalUrl`, linhas 82-89) e 🗑️ remover.

> ✅ **Revisão de boa-fé atendida:** a remoção **pede confirmação** (`Alert` com "Cancelar" e
> "Remover" marcado como `destructive`, linhas 55-78) — não há exclusão por toque único. E se a
> gravação falhar, o `catch` **recarrega a lista do disco** (linha 73), desfazendo a remoção
> otimista da tela. Estado e disco não ficam divergentes.

### 7.3 `src/screens/ComoUsar.js` (271 linhas)

Manual dentro do app. Define um componente interno `FeatureBlock` (linhas 23-36) que escolhe a
família do ícone por parâmetro (`Feather`, `Ionicons` ou `MaterialCommunityIcons`) e padroniza
ícone + título + texto. Documenta os **5 passos da busca** e depois as funcionalidades adicionais —
limpar campo, histórico, favoritar, compartilhar, PDF — **renderizando os próprios ícones da
interface dentro do texto explicativo** (linhas 90, 102, 108), para que a pessoa reconheça o
símbolo na tela real.

### 7.4 `src/screens/InfoScreen.js` (114 linhas)

Explica a ausência da busca por nome (§1.2) e oferece dois links externos via `Linking.openURL`:
a wiki do DataJud e a consulta pública do CNJ.

### 7.5 `src/screens/GroupInfoScreen.js` (238 linhas)

Ficha do projeto e da equipe: nome, RM, GitHub e **foto** de cada integrante
(`assets/fotos/*.png`), link para o repositório de origem e a data da apresentação.

---

## 8. 🧪 A geração `beta/` — o que ela tem a mais

### 8.1 `beta/src/screens/BuscaFiltro.js` (264 linhas) — busca por filtro

Consulta o DataJud **sem o número do processo**: por **classe processual**, **órgão julgador** e
**intervalo de datas**, usando `@react-native-community/datetimepicker` (dependência que só existe
no `beta/package.json`). Tem `formatDateForAPI` (linhas 21-30) convertendo data para `YYYY-MM-DD`
com validação de ano entre 1900 e 2100, e os comentários do topo registram duas correções já feitas
(`ReferenceError: formatarData` e um aviso de `Text`).

> 🟡 **Regressão arquitetural:** esta tela **reescreve as listas `tiposJustica` e `tribunais`
> inline** (linhas 42-44) em vez de importar `../data/tribunaisData.js`, que existe no mesmo
> projeto e é idêntico ao da raiz. São duas fontes da mesma verdade no mesmo app.

### 8.2 `beta/src/data/classesData.js` (24.648 linhas) — Tabela Processual Unificada

**3.521 classes processuais do CNJ**, cada uma com `codigo`, `Cód. Pai`, `Sigla`, `Glossário`
(a definição jurídica completa) e `fonte` (ex.: `CJF`). É o maior ativo de dados do repositório e
o que viabiliza a busca por classe com nome legível.

### 8.3 `beta/src/screens/ApiStf.js` (253 linhas) — tentativa de alcançar o STF

Mesma mecânica da busca por número, apontando para o alias `api_publica_stf` (linha 18).
O próprio código declara a incerteza, e isso é honestidade técnica registrada em comentário:

> `// Alias para STF - NÃO CONFIRMADO na documentação oficial encontrada. Pode não funcionar.`

🔴 **Avaliação:** o STF **não integra** a base do DataJud do CNJ, logo esse alias tende a responder
erro. `Não comprovado` nesta sessão — exigiria chamada de rede ao DataJud, que não foi executada.

### 8.4 Fiação das rotas do `beta` — divergência que muda o comportamento

Em `beta/src/routes/tabs.routes.js:58`, a aba rotulada **"Busca STF"** (`ApiTab`) aponta para o
componente **`ApiStf`**, não para `Api`. E `beta/src/screens/Home.js` é **idêntico** ao da raiz —
seu botão "Buscar por Número do Processo" navega para `ApiTab` (linha 28).

**Consequência medida:** no `beta`, o botão principal da tela inicial leva à tela do STF, cujo
alias é declaradamente não confirmado. A busca que funciona (`Api`, 567 linhas) só é alcançável
pelo menu lateral, em `ApiDrawer`.

---

## 9. ⚙️ Esteira de CI/CD — 4 workflows, 887 linhas

| Workflow | Linhas | Dispara em | Jobs |
| --- | --- | --- | --- |
| `ci.yml` | 214 | push, PR, agendado | `validate` (matriz de Node), `lint`, `build`, `dependencies` |
| `code-quality.yml` | 187 | push, PR, agendado | `analysis`, `coverage`, `docs`, `report` |
| `build-release.yml` | 229 | push de tag, manual | `prepare`, `build-android`, `build-ios`, `release` |
| `deploy.yml` | 257 | manual | `pre-deploy`, `deploy-android`, `deploy-ios`, `deploy-web` |

**O que a esteira pretende fazer:** instalar dependências (`npm ci`), rodar
`npm audit --audit-level=moderate`, validar a sintaxe do `package.json` e do `app.json`, listar a
estrutura de arquivos, calcular métricas de complexidade por contagem, gerar relatórios e publicá-los
como artefatos.

### 9.0 🔴 O que ela realmente faz: **a esteira está vermelha inteira**

Medido em 03/12/2026 por `gh run list` — as **três** execuções disparadas pelo último push
(`adcd0ee`, 08/10/2026 15:00 UTC) **falharam**:

| Workflow | Resultado | Duração |
| --- | --- | --- |
| 🔍 CI - Validação e Testes | **failure** | **6h02m** |
| 📊 Qualidade de Código | **failure** | 45 s |
| 🚀 Build & Release | **failure** | 31 s |

Resultado job a job, medido por `gh api .../actions/runs/<id>/jobs`:

| Workflow | Job | Resultado | Passo que quebrou |
| --- | --- | --- | --- |
| CI | 📋 Validação (18.x, 20.x, 22.x) | ✅ success | — |
| CI | 🔎 Linting & Análise | ✅ success | — |
| CI | 🏗️ Build & Verificação | 🔴 **cancelled após 6h01m** | `✨ Limpar cache Expo` |
| CI | 📦 Análise de Dependências | 🔴 failure (3 s) | `Set up job` |
| CI | 🔐 Segurança | 🔴 failure (7 s) | `Set up job` |
| CI | ✅ Status Final | ✅ **success** | — (ver §9.3) |
| Qualidade | 🔬 Análise Estática | ✅ success | — |
| Qualidade | 📈 Cobertura de Testes | 🔴 failure | `Set up job` |
| Qualidade | 📚 Documentação | 🔴 failure | `Set up job` |
| Qualidade | 📋 Relatório Final | 🔴 failure | `Set up job` |
| Build & Release | 📋 Preparação | ✅ success | — |
| Build & Release | 🤖 Build Android | 🔴 failure | `Set up job` |
| Build & Release | 🍎 Build iOS | 🔴 failure | `Set up job` |
| Build & Release | 📦 Criar Release | ⏭️ skipped | dependência reprovada |

**Nenhum APK, nenhum relatório e nenhum artefato sai desta esteira hoje.**

### 9.1 🔴 O que a esteira **não** faz — e parece fazer

Esta é a conclusão mais importante da seção, e está medida:

| Medição | Resultado |
| --- | --- |
| Arquivos `*.test.js` / `*.spec.js` | **0** |
| `jest.config.*` | **0** |
| Script `test` ou `lint` no `package.json` | **0** (`grep` retorna vazio) |
| Configuração de ESLint / Prettier / Babel na raiz | **0** |

E o passo do job `coverage` em `code-quality.yml:83` chama-se, literalmente:

> `- name: 🧪 Executar testes (simulado)`

**Leitura honesta:** os jobs que passaram (`validate` em três versões de Node, `lint`, `analysis`,
`prepare`) provam que `npm ci` funciona e que `package.json` e `app.json` têm JSON válido.
**Não provam o comportamento de nenhuma função do aplicativo.** E o job que deveria reportar
cobertura — `📈 Cobertura de Testes` — nem chega a executar: reprova no `Set up job` (§9.2).
Portanto não existe, hoje, nem teste nem número de cobertura: existe o **nome** de um passo de
teste dentro de um job que não roda.

### 9.2 🔴 Causa 1, medida: as ações de artefato retiradas pelo GitHub

`actions/upload-artifact@v3` aparece **8 vezes** e `actions/download-artifact@v3` **3 vezes**
(as demais ações estão atuais: `checkout@v4` 16×, `setup-node@v4` 13×, `setup-java@v4` 2×).
A v3 dessas duas ações foi retirada pelo GitHub; um job que a referencia **falha no `Set up job`**,
antes de executar o primeiro passo — exatamente o que a tabela do §9.0 mostra.

**Caso-controle que discrimina**, cruzando "o job usa `artifact@v3`?" com "o job reprovou no
`Set up job`?":

| Grupo | Jobs | Resultado medido |
| --- | --- | --- |
| **Usa `artifact@v3`** | `dependencies`, `security`, `coverage`, `docs`, `report`, `build-android`, `build-ios` | **7 de 7 reprovaram no `Set up job`** |
| Usa, mas não executou | `release` | pulado por dependência — não é contraexemplo |
| **Não usa** | `validate`, `lint`, `status`, `analysis`, `prepare`, `notify` | **6 de 6 passaram** |
| Não usa, reprovou por outra causa | `build` | cancelado em 6h01m — causa identificada no §9.3 |

Zero contraexemplos nos dois sentidos: a condição não só **detecta** a falha, ela **separa** quem
falha de quem passa. Trocar as 11 referências para `@v4` é o conserto.

### 9.3 🔴 Causa 2, medida: servidor de desenvolvimento dentro do CI

`ci.yml:100-101` executa, dentro do job `build`:

```yaml
- name: ✨ Limpar cache Expo
  run: npm run start -- --clear || true
```

Isso é `expo start` — um **servidor que não termina**. Medição do job `🏗️ Build & Verificação`:
começou às **15:01:23** e foi cancelado às **21:02:18**, isto é **6h01m**, o teto de tempo de um
job no GitHub Actions. O passo registrado como cancelado é, nominalmente,
**`✨ Limpar cache Expo`**.

O `|| true` não ajuda: ele mascararia um erro, mas não encerra um processo que nunca sai. Resultado
líquido: **6 horas de runner queimadas por push**, e o job nunca conclui.

### 9.4 🔴 Causa 3, a mais grave: um indicador que **não consegue reprovar**

`ci.yml:190-214`, job `✅ Status Final`:

- `needs: [validate, lint, build, dependencies, security]`
- `if: always()` — roda mesmo com os anteriores reprovados;
- os passos são **`echo` fixos**: `"✅ Análise de dependências: Completa"`,
  `"✅ Verificação de segurança: Completa"`, `"🎉 Pipeline de CI executado com sucesso!"`;
- **em nenhum momento ele lê `needs.<job>.result`.**

Como todo `echo` devolve status 0, o job conclui **`success` em qualquer cenário**. Medido na
execução de 08/10: `dependencies` **reprovou**, `security` **reprovou**, `build` foi **cancelado
após 6 horas** — e o `✅ Status Final` concluiu **success**, imprimindo que o pipeline executou com
sucesso.

> 🔴 **É um instrumento sem estado de reprovação.** Não existe entrada capaz de fazê-lo acusar
> falha. Um painel que aprova sempre é pior do que painel nenhum: ensina a confiar no que não foi
> verificado. O conserto é condicionar a saída a `needs.*.result` e **falhar** (`exit 1`) quando
> qualquer dependência não for `success`.

### 9.5 🟡 Risco adicional: dependência auto-referente

`package.json:19` declara `"cp2-api-cnj": "file:"` dentro do pacote cujo `name` é
`"cp2-api-cnj"` (linha 2) — o pacote depende de si mesmo, por caminho vazio. O mesmo consta em
`cp2-api/cp2-api-cnj/package.json:19`.

`Não comprovado` como causa de falha: os jobs `validate` (nas três versões de Node) e `lint`
**passaram**, e ambos rodam `npm ci` — ou seja, a instalação funcionou na prática. Fica registrado
como declaração incorreta a limpar, não como defeito ativo.

---

## 10. 🐞 Defeitos medidos no aplicativo

Cada linha tem arquivo, linha e a evidência que a sustenta.

| # | Onde | Defeito | Evidência | Impacto |
| --- | --- | --- | --- | --- |
| 1 | `src/screens/GroupInfoScreen.js:27` | `Alert.alert` chamado **sem importar `Alert`** | o bloco de `import` (linhas 3-12) traz `StyleSheet, Text, View, ScrollView, SafeAreaView, TouchableOpacity, Linking, Image` — não traz `Alert`. Medição calibrada em 7 arquivos: 3 que usam `Alert` **importam**; este usa e **não** importa | 🔴 Se `Linking.openURL` rejeitar (sem navegador, URL inválida), o `catch` lança `ReferenceError` em vez de avisar. O caminho de erro é o único quebrado |
| 2 | `src/screens/InfoScreen.js:33-34` | Markdown literal dentro de `<Text>`: `**não oferece suporte oficial direto…**` | React Native não interpreta Markdown em `Text` | 🔴 Usuário lê os asteriscos na tela |
| 3 | `src/screens/Api.js:101` e `:232` | Comparação com `t.sigla`, campo **que não existe** | `grep -c sigla src/data/tribunaisData.js` → **0**. Os itens só têm `nome`, `url`, `tipo` | 🟡 Metade da condição é sempre `undefined`; o casamento depende só do `nome` |
| 4 | `src/screens/Api.js:100` e `:232` | `t.nome.toUpperCase().includes(tribunalNomeApi?.toUpperCase() \|\| '')` | quando a API não devolve `tribunal`, o `\|\| ''` faz `includes('')` ser **sempre verdadeiro** → casa o **primeiro** item da lista, o placeholder com `url: ''` | 🟡 Falha fechada: `url` vazia é falsa e a guarda da linha 106 aborta com alerta. Não corrompe dado |
| 5 | `src/screens/Api.js:214` e `:314` | Botão "Buscar" habilita com **7 dígitos**, mas o número unificado tem **20** e o campo diz "Digite apenas os 20 números" | limiar `input.trim().length < 7` | 🟡 **Erro de boa-fé:** com número incompleto a pessoa recebe "Nada encontrado" — que sugere processo inexistente — em vez de "número incompleto" |
| 6 | `src/utils/pdfService.js:131`, `:135`, `:141-153` | Dados da API interpolados no HTML **sem escape** de `&`, `<`, `>` | interpolação direta de `nome`, `nomeMovimento`, `assuntosTexto` | 🟡 Relatório corrompido quando o dado contém `<` |
| 7 | `src/context/ThemeContext.js` | Preferência de tema **não persiste** | 0 ocorrências de `AsyncStorage` no arquivo | 🟡 Escolha do usuário se perde ao fechar o app |
| 8 | `src/routes/index.js:9-10` | Tema da navegação lê `useColorScheme()` (sistema), não o `ThemeContext` | duas fontes de verdade para tema | 🟡 Cabeçalho e fundo da navegação discordam das telas quando a preferência é manual |
| 9 | `App.js:13` | `StatusBar` fixa em `style="light"` | literal, sem depender do tema | 🟡 Contraste invertido no tema claro |
| 10 | `drawer.routes.js` × `tabs.routes.js` | 5 telas registradas **duas vezes**, com estado independente | §4.3 | 🟡 Estrela de favorito desatualizada entre as duas instâncias de `Api` |
| 11 | `cp2-api/cp2-api-cnj/` | Projeto **não inicia**: `App.js:2-3` importa `./src/`, inexistente | `ls` → `No such file or directory` | 🟡 Pasta histórica; nenhum impacto em produção |
| 12 | `beta/src/routes/tabs.routes.js:58` + `beta/src/screens/Home.js:28` | Botão principal da Home leva à tela **STF** (alias não confirmado) | `ApiTab` → `ApiStf` | 🔴 **no `beta`**: o caminho mais óbvio do app é o que tende a não responder |
| 13 | `beta/src/screens/BuscaFiltro.js:42-44` | Listas de tribunais duplicadas inline, havendo `data/tribunaisData.js` no projeto | — | 🟡 Duas fontes da mesma verdade |
| 14 | 3 arquivos | Mapa de sigilo e teto de 15 movimentos **repetidos** em tela, texto e PDF | `Api.js:240`, `Api.js:169`, `pdfService.js:110` | 🟡 Mudança de regra exige três edições; a quarta esquecida vira divergência |

Os defeitos da **esteira de CI/CD** estão no §9 (três causas medidas, todas vermelhas hoje) e não
se repetem aqui.

### 10.1 Ordem de conserto sugerida, por custo contra benefício

| Prioridade | O quê | Onde | Custo |
| --- | --- | --- | --- |
| 1️⃣ | `✅ Status Final` passar a reprovar de verdade | `ci.yml:190-214` | baixo — é o que faz todo o resto ficar visível |
| 2️⃣ | `artifact@v3` → `@v4` (11 referências) | 3 workflows | baixo — destrava 7 jobs |
| 3️⃣ | Remover o passo `✨ Limpar cache Expo` | `ci.yml:100-101` | baixo — devolve 6 h de runner por push |
| 4️⃣ | Importar `Alert` | `GroupInfoScreen.js:3-12` | trivial — conserta o único caminho de erro quebrado |
| 5️⃣ | Tirar o `**` do texto | `InfoScreen.js:33-34` | trivial — defeito visível ao usuário |
| 6️⃣ | Exigir 20 dígitos, com mensagem própria para número incompleto | `Api.js:214` e `:314` | baixo — elimina o erro de boa-fé |
| 7️⃣ | Escapar `&`, `<`, `>` no HTML do relatório | `pdfService.js` | baixo |
| 8️⃣ | Persistir a preferência de tema | `ThemeContext.js` | baixo |
| 9️⃣ | Chave do DataJud para `app.json → extra` + `expo-constants` | 4 arquivos | médio — ponto único e caminho de rotação |
| 🔟 | Decidir o destino de `beta/` e `cp2-api/`: promover, arquivar ou remover | raiz | decisão de produto, não técnica |

---

## 11. ⚖️ Achado examinado e **refutado**: a chave de API no código

Registrado com o motivo, para não voltar como achado novo em revisão futura.

**O fato:** a chave de autorização do DataJud está literal no código, em **4 arquivos** —
`src/screens/Api.js:166`, `beta/src/screens/Api.js`, `beta/src/screens/ApiStf.js:15`,
`beta/src/screens/BuscaFiltro.js:17` — e o repositório é **público**.

**Por que não é vazamento de credencial:**

1. **Natureza da chave.** É a **chave pública oficial** que o CNJ publica na wiki do DataJud para
   qualquer consumidor da API. Não é credencial de conta, não identifica o autor, não dá acesso
   privilegiado. O próprio código declara isso em comentário: `beta/src/screens/ApiStf.js:14` —
   *"Chave pública oficial da Wiki do CNJ"*.
2. **Explorabilidade.** Não há nada a explorar que já não esteja publicado pela fonte oficial.
   Nenhum ativo do autor fica exposto.
3. **Intencionalidade.** Está documentada no código, não é descuido.

**Veredito:** ❌ **não é falha de segurança.** Permanece como **nota de arquitetura**: configuração
embutida em quatro arquivos, sem ponto único e sem caminho de rotação — se o CNJ trocar a chave,
são quatro edições em dois projetos. O lugar natural dela é `app.json → extra` lido por
`expo-constants`.

---

## 12. 🧰 Tecnologias, medidas no `package.json`

| Camada | O que é usado |
| --- | --- |
| Runtime | React **18.3.1**, React Native **0.76.9**, Expo **~52.0.46**, nova arquitetura ligada (`newArchEnabled: true`) |
| Navegação | `@react-navigation/native` 7.1.6, `drawer` 7.3.8, `bottom-tabs` 7.3.10, `stack` 7.2.10 |
| Rede | `axios` ^1.8.4 |
| Persistência | `@react-native-async-storage/async-storage` 1.23.1 |
| Formulário | `@react-native-picker/picker` 2.9.0 |
| Documentos | `expo-print` ~14.0.3, `expo-sharing` ~13.0.1, `expo-file-system` ~18.0.12 |
| Gestos / UI | `react-native-gesture-handler` ~2.20.2, `react-native-reanimated` ~3.16.1, `react-native-screens` ~4.4.0, `react-native-safe-area-context` 4.12.0 |
| Ícones | `@expo/vector-icons` — **três famílias**: Feather, Ionicons, MaterialCommunityIcons |
| Build | EAS, `projectId` `6487e307-861c-4579-91d5-72c04687fd91`; 4 perfis em `eas.json` (`preview` APK, `preview2` assembleRelease, `preview3` dev client, `production`) |
| Identificador | `com.carmipa.cp2apicnj` (Android e iOS) |

> 🟡 **Nota:** `@expo/vector-icons` é importado em **8 dos 12 arquivos** de `src/`, mas **não está
> declarado** em `dependencies` (medido: `grep` no `package.json` → ausente). Funciona porque vem
> transitivamente com o `expo`. Dependência implícita: uma atualização do Expo que a removesse
> quebraria metade da interface.

---

## 13. 🚦 Veredito do mapeamento

| Pergunta | Resposta medida |
| --- | --- |
| O app está completo no que se propõe? | ✅ Sim, na geração `src/`: busca, exibição rica, favoritos, histórico, texto e PDF funcionam como um conjunto coerente |
| A arquitetura é limpa? | ✅ Separação real entre `routes`, `screens`, `context`, `data` e `utils`; tema centralizado em um contexto; dados de referência fora das telas |
| O código instala? | ✅ Sim. `npm ci` passou nos jobs `validate` (Node 18.x, 20.x, 22.x) e `lint` da execução de 08/10 |
| A qualidade é comprovada? | 🔴 **Não.** Zero testes automatizados; a esteira **simula** testes (`code-quality.yml:83`). Nenhum comportamento do app está provado por execução |
| A esteira de CI/CD funciona? | 🔴 **Não.** As 3 execuções do último push falharam; 7 jobs reprovam no `Set up job` por ações `artifact@v3` retiradas, 1 job queima 6 h com `expo start`, e o indicador de status **não tem estado de reprovação** (§9.0 a §9.4) |
| Está pronto para produção? | 🟡 Como trabalho acadêmico entregue, **sim** — há APK, vídeo e apresentação. Como produto, **não**: 14 itens no §10, esteira vermelha no §9, zero teste e nenhum tratamento de limite de requisições |
| Há risco de segurança? | ✅ Nenhum medido. O único candidato foi examinado e refutado (§11). Nenhum segredo privado está versionado |

**O que este software representa, no fim:** um app de consulta processual **tecnicamente honesto** —
que admite na própria interface o que a API não permite fazer, que declara em comentário quando um
alias não foi confirmado, e que resolve bem o problema real de ler o JSON irregular do DataJud,
onde o mesmo campo muda de lugar conforme o tribunal. Suas fragilidades não estão na ideia nem na
estrutura: estão na **ausência de prova executável** e na **convivência não sinalizada de três
gerações** dentro do mesmo repositório.

---

## 14. ▶️ Como rodar

```bash
npm install          # ver a ressalva do §9.2, item 3
npm start            # Expo
npm run android      # Android
npm run ios          # iOS
npm run web          # Web
```

Build via EAS: `eas build -p android --profile preview` gera APK.

---

## 15. 🔬 Procedência deste mapeamento

Para que qualquer leitor possa refazer a medição e contestá-la:

| O quê | Como foi medido |
| --- | --- |
| Estado do repositório | `git rev-parse`, `git status --porcelain`, `git rev-list --left-right --count` → `main` = `origin/main` = `adcd0ee`, árvore limpa |
| Visibilidade | `gh repo view --json visibility` → `PUBLIC`, criado 22/01/2026, push 08/10/2026 |
| Inventário | `find` excluindo `.git` → 103 arquivos; `wc -l` por conjunto |
| Código | leitura integral de `src/` (12 arquivos), dos arquivos exclusivos de `beta/` e dos 4 workflows |
| Divergência entre gerações | `diff` arquivo a arquivo |
| Contagem de tribunais | `grep -c "tipo: '<ramo>'"` por ramo, somando 91 + 1 placeholder |
| `Alert` usado sem importar | extração dos blocos de `import` multilinha e busca do identificador — calibrado nos dois sentidos: 3 arquivos legítimos que usam **e importam** foram aceitos, 3 que não usam saíram neutros, 1 defeito isolado |
| Esteira de CI/CD | `gh run list` e `gh api .../actions/runs/<id>/jobs` na execução real de 08/10/2026 |
| Ações `artifact@v3` | correlação job × referência, com os dois grupos conferidos (7 de 7 reprovam, 6 de 6 passam) |

**O que este documento não mediu, e por isso não afirma:** nenhuma chamada foi feita à API do
DataJud, logo o comportamento em rede — resposta real dos aliases, formato por tribunal, limite de
requisições e o alias do STF — permanece `Não comprovado`. O aplicativo também não foi executado em
aparelho ou emulador: os defeitos do §10 saem de leitura de código, e os itens 1, 2, 5 e 12 são os
que mais claramente se confirmariam em tela.

---

*Mapeamento levantado em 03/12/2026 por leitura integral de `src/` (1.906 linhas), `beta/src/`
(2.182 linhas de código + 24.648 de dados), 887 linhas de workflows, os arquivos de configuração
das três gerações e a medição das execuções reais da esteira no GitHub.
Commit de referência: `adcd0ee`.*
