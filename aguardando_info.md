# Aguardando Informações Complementares — Programas Sociais

> **Objetivo deste documento:** Registrar todas as alterações temporárias feitas no painel enquanto aguardamos os dados completos de três programas sociais, para que qualquer desenvolvedor ou IA consiga localizar, revisar e **reverter tudo com segurança** assim que o arquivo `output/info_Programas_Sociais.json` estiver completo novamente.

---

## 1. Contexto e Programas Pendentes

Na atualização atual de `output/info_Programas_Sociais.json`:

- Os programas abaixo **estão aguardando informações complementares** e foram temporariamente desconsiderados da visualização:
  1. **`PLES`** — Passe Livre Estudantil (o JSON atual não contém `PLES_Ativo_Beneficios` e possui apenas colunas parciais de escolaridade)
  2. **`CAUT`** — Carteira de Identificação do Autista (chaves `CAUT_*` ausentes no JSON atual)
  3. **`PPID`** — Passaporte da Pessoa Idosa (chaves `PPID_*` ausentes no JSON atual)
- Os 6 programas completos permanecem ativos e compõem `TODS` (*Todos Programas*) no próprio JSON:
  - `MAES` (Mães de Goiás)
  - `AFUT` (Aprendiz do Futuro)
  - `DIGN` (Dignidade)
  - `GPEL` (Goiás Por Elas)
  - `GINC` (Goiás + Inclusivo)
  - `PLPD` (Passe Livre da Pessoa com Deficiência)

> **Observação sobre `TODS` (*Todos Programas*):** No `output/info_Programas_Sociais.json` atualizado, as chaves `TODS_*` já foram geradas desconsiderando `PLES`, `CAUT` e `PPID` (inclusive preservando a deduplicação real de `TODS_*_Pessoas` entre os 6 programas completos). Por isso, o painel mantém os valores de `TODS_*` lidos diretamente do JSON, sem sobrescrevê-los por soma simples.

---

## 2. Marcador Único para Localização Rápida

Todas as alterações temporárias no código-fonte, HTML, CSS e testes foram marcadas com a tag:

```text
[AGUARDANDO_INFO]
```

Para localizar rapidamente todas as ocorrências no repositório:

- **PowerShell:**
  ```powershell
  Select-String -Path index.html, assets/css/dashboard.css, assets/js/*.js, tests/*.js -Pattern 'AGUARDANDO_INFO'
  ```
- **ripgrep (`rg`):**
  ```bash
  rg "AGUARDANDO_INFO" index.html assets tests
  ```

---

## 3. Mapa Completo das Alterações Realizadas

### 3.1. Carga e Validação de Dados (`assets/js/data.js`)
- Exportadas constantes temporárias:
  - `PENDING_INFO_PROGRAMS = Object.freeze(['PLES', 'CAUT', 'PPID'])`
  - `ACTIVE_TODS_PROGRAMS = Object.freeze(['MAES', 'DIGN', 'GPEL', 'GINC', 'PLPD', 'AFUT'])`
- Em `buildGeoData()`:
  - `regularKeys` passou a validar apenas os 6 programas completos + `TODS`: `['MAES', 'DIGN', 'GPEL', 'GINC', 'PLPD', 'AFUT', 'TODS']`.
  - `CAUT`, `PPID` (`pendingRegularKeys`) e `PLES` (`plesKeys`) foram removidos da chamada obrigatória `validateRecord(social, code, regularKeys, 'info_Programas_Sociais.json')`.
  - Todas as propriedades de `CAUT_*`, `PPID_*` e `PLES_*` são atribuídas como `null` em `properties` para impedir o vazamento de dados parciais (como colunas parciais de escolaridade do PLES).

### 3.2. Regras Centrais, Métricas e Colunas (`assets/js/core.js`)
- Importado `PENDING_INFO_PROGRAMS` de `./data.js` e definidos/exportados:
  - `PENDING_INFO_MESSAGE`
  - `isPendingInfoProgram(programCode)`
  - `isPendingInfoState(state)`
- Em `validateProgramTotalsDryRun()`:
  - Programas pendentes são ignorados na lista `expectedKeys` e na agregação de `detailTotals`, evitando falsos alertas de campos ausentes.
- Em `MetricSelectors.getProgramMetric()`:
  - Quando `isPendingInfoProgram(state.progPrograma)` é verdadeiro:
    - `isPendingInfo: true`
    - `label` e `title` indicam `"Aguardando informações complementares"`
    - `rawValue`, `value`, `statusValue` e `displayValue` retornam `null`
    - `getStatus` retorna `Utils.getSignalStatus(null, maxVal, true)` (`Sem Dados`)
- Em `ColumnSelectors.getProgramColumns()`:
  - Quando `isPendingInfoProgram(progPrograma)` é verdadeiro, retorna colunas neutras (`Município`, `População`, `Situação = "Aguardando informações complementares"`) em vez dos números parciais.

### 3.3. Interface, Avisos e Sobreposição (`index.html`, `assets/css/dashboard.css`, `assets/js/controls.js`)
- **`index.html`**:
  - Em `#panel-prog`, abaixo de `#sel-prog-programa`:
    - `#prog-tods-notice`: aviso discreto quando `TODS` está selecionado informando que `PLES`, `CAUT` e `PPID` estão temporariamente desconsiderados.
    - `#prog-pending-notice` / `#prog-pending-notice-text`: aviso em destaque na barra lateral quando um programa pendente é selecionado.
  - Em `#main-map-area`:
    - `#pending-program-overlay` / `#pending-program-card`: mensagem centralizada sobre mapa/tabela/correlação (com `z-index: 660`, abaixo do `#sidebar` em `700`, permitindo trocar de programa livremente) contendo título do programa, mensagem de aguardo de informações complementares e botão `#btn-pending-return-tods` (*"Voltar para Todos Programas"*).
- **`assets/css/dashboard.css`**:
  - Bloco final `/* [AGUARDANDO_INFO] ... */` com estilos responsivos e de tema claro/escuro para `.prog-info-notice`, `#pending-program-overlay`, `#pending-program-card`, `#btn-pending-return-tods` e regra `body[data-pending-program="true"] #side-panel { display: none !important; }`.
- **`assets/js/controls.js`**:
  - `updateProgramControls(programa, activeTab)`: oculta controles de status/métrica/modalidade quando `isPending`, controla `#prog-tods-notice`, `#prog-pending-notice`, `#pending-program-overlay` e `document.body.dataset.pendingProgram`.
  - Também executado ao trocar `activeTab` (para ocultar imediatamente o aviso ao voltar para `CadÚnico`).
  - Clique em `#btn-pending-return-tods` retorna `progPrograma` para `'TODS'`.

### 3.4. Módulos de Visualização (`panel.js`, `map.js`, `table.js`, `scatter.js`, `app.js`)
- **`assets/js/panel.js`**:
  - `renderPanel()`: oculta `#side-panel` e destrói gráficos quando `isPendingInfoState(state)` é verdadeiro.
  - `renderRadarChart()`: filtra `!isPendingInfoProgram(programa)` dos eixos do radar (exibindo apenas os 6 programas completos).
  - `getRadarContext()`: omite a menção a `PLES` no rótulo do radar enquanto `isPendingInfoProgram('PLES')`.
- **`assets/js/map.js`**:
  - Tooltip do mapa em `updateLayer()`: exibe `"Situação: Aguardando informações complementares"` para programas pendentes.
- **`assets/js/table.js`**:
  - `updateTable()`: desabilita `#btn-export` e exibe linha única com `PENDING_INFO_MESSAGE` quando `isPendingInfoState(state)`.
  - Listener de `#btn-export`: retorna imediatamente se `isPendingInfoState(State.getState())`.
- **`assets/js/scatter.js`**:
  - Atualiza o texto de `#scatter-empty` para `PENDING_INFO_MESSAGE` quando `isPendingInfoState(state)`.
- **`assets/js/app.js`**:
  - `HeaderInfoModule.update()`: atualiza `#dynamic-badge` com `"<Programa>: aguardando informações complementares"`.

### 3.5. Testes Atualizados / Adicionados
- **`tests/core.test.js`**:
  - Substituído `PLES` por `TODS` no teste de ajuda de criticidade.
  - Adicionados testes garantindo que `PLES`, `CAUT` e `PPID` ficam `null` no `geojsonData`, retornam métricas `null` / situação pendente e que `TODS_*_Beneficios` concorda com a soma dos 6 programas completos sem `missingValues`/`invalidValues` no dry-run.
- **`tests/dashboard.spec.js`**:
  - Teste de radar ajustado para validar exclusão de `PLES`, `CAUT` e `PPID` e foco do diálogo em `MAES`.
  - Adicionado teste Playwright cobrindo a exibição da mensagem de informações complementares para `PLES`, `CAUT` e `PPID`, ocultação do painel lateral, bloqueio do botão de exportação, retorno via botão *"Voltar para Todos Programas"* e troca para `CadÚnico`.
- **`tests/cartogram.spec.js`**:
  - Linha 186: trocado `['TODS', 'MAES', 'PLES']` por `['TODS', 'MAES', 'AFUT']`.
- **`tests/chart-lifecycle.spec.js`**:
  - Linha 49: filtro `!isPendingInfoProgram(key)` no cálculo esperado do radar.

---

## 4. Como Reverter Futuramente

### Cenário A — Reversão Completa (quando PLES, CAUT e PPID estiverem todos completos no JSON)

1. **Verificar o JSON atualizado (`output/info_Programas_Sociais.json`):**
   - Confirmar que todos os 246 municípios possuem:
     - Todas as 6 chaves (`Acumulado`/`Ativo`/`Descredenciado` × `Beneficios`/`Pessoas`) para `MAES`, `DIGN`, `GPEL`, `GINC`, `CAUT`, `PLPD`, `PPID`, `AFUT` e `TODS`.
     - Todas as 9 chaves `PLES_*` (`PLES_Ativo_Beneficios` + 8 modalidades de ensino).
     - `TODS_*` já recalculado na origem incluindo todos os programas.
2. **Reverter `assets/js/data.js`:**
   - Remover `PENDING_INFO_PROGRAMS`, `ACTIVE_TODS_PROGRAMS` e `pendingRegularKeys`.
   - Restaurar `regularKeys` incluindo `'CAUT'` e `'PPID'`:
     ```js
     const regularKeys = ['MAES', 'DIGN', 'GPEL', 'GINC', 'CAUT', 'PLPD', 'PPID', 'AFUT', 'TODS']
       .flatMap(program => ['Acumulado', 'Ativo', 'Descredenciado']
         .flatMap(status => ['Beneficios', 'Pessoas'].map(metric => `${program}_${status}_${metric}`)));
     ```
   - Restaurar `validateRecord(social, code, [...regularKeys, ...plesKeys], 'info_Programas_Sociais.json')`.
   - Restaurar a cópia direta dos valores do JSON em `properties`:
     ```js
     ...Object.fromEntries([...regularKeys, ...plesKeys].map(key => [key, social[key]])),
     ```
3. **Reverter `assets/js/core.js`:**
   - Remover importação de `PENDING_INFO_PROGRAMS` e remover `PENDING_INFO_PROGRAM_SET`, `PENDING_INFO_MESSAGE`, `isPendingInfoProgram`, `isPendingInfoState` (inclusive dos `export`).
   - Remover filtros de `isPendingInfoProgram` em `validateProgramTotalsDryRun()`.
   - Remover ramificações `isPending` em `MetricSelectors.getProgramMetric()` e `ColumnSelectors.getProgramColumns()`.
4. **Reverter interface (`index.html`, `assets/css/dashboard.css`, `assets/js/controls.js`):**
   - Remover `#prog-tods-notice`, `#prog-pending-notice` e `#pending-program-overlay` de `index.html`.
   - Remover o bloco final `/* [AGUARDANDO_INFO] ... */` de `assets/css/dashboard.css`.
   - Em `assets/js/controls.js`, remover os imports/referências aos elementos de aviso, restaurar `updateProgramControls(programa)` original e remover o listener de `#btn-pending-return-tods`.
5. **Reverter módulos de visualização:**
   - `assets/js/panel.js`: remover o retorno antecipado `if (isPendingInfoState(state))`, restaurar `label` do `getRadarContext` com `PLES` e restaurar `labels = Object.keys(PROGRAMAS).filter(programa => programa !== 'TODS')` em `renderRadarChart`.
   - `assets/js/map.js`: remover o `if (isPendingInfoProgram(state.progPrograma))` no tooltip.
   - `assets/js/table.js`: remover bloqueio de `isPendingInfoState` em `updateTable()` e no clique de `btnExport`.
   - `assets/js/scatter.js`: remover alteração condicional de `emptyState.textContent`.
   - `assets/js/app.js`: remover `if (isPendingInfoState(state))` em `HeaderInfoModule.update()`.
6. **Reverter testes:**
   - `tests/core.test.js`: restaurar `'PLES'` no loop de `criticity help` e remover os dois testes temporários `[AGUARDANDO_INFO]`.
   - `tests/dashboard.spec.js`: restaurar o teste `radar PLES does not inherit hidden status/metric and dialog restores focus` selecionando `'PLES'` e remover o teste temporário `pending programs display complementary-info notice...`.
   - `tests/cartogram.spec.js`: restaurar `for (const program of ['TODS', 'MAES', 'PLES'])`.
   - `tests/chart-lifecycle.spec.js`: remover `!isPendingInfoProgram(key)` do cálculo esperado do radar.
7. **Recompilar e validar:**
   ```powershell
   npm test
   npm run build
   npm run test:browser
   ```
8. **Remover este arquivo (`aguardando_info.md`)** após confirmar que todas as referências `[AGUARDANDO_INFO]` foram removidas e todos os testes passaram.

---

### Cenário B — Reversão Parcial (se apenas 1 ou 2 programas ficarem completos antes dos demais)

Caso algum dos três programas (`PLES`, `CAUT` ou `PPID`) receba dados completos antes dos outros:

1. Em `assets/js/data.js`:
   - Remova o código do programa pronto de `PENDING_INFO_PROGRAMS`.
   - Se for `CAUT` ou `PPID`: mova-o de `pendingRegularKeys` para `regularKeys` (e adicione-o a `ACTIVE_TODS_PROGRAMS`).
   - Se for `PLES`: adicione `...plesKeys` à chamada de `validateRecord` e copie `plesKeys.map(key => [key, social[key]])` em `properties` em vez de atribuir `null`.
2. Em `index.html`:
   - Atualize o texto de `#prog-tods-notice` listando apenas os programas que ainda estiverem pendentes.
3. Atualize os testes em `tests/core.test.js` e `tests/dashboard.spec.js` para refletir apenas os programas ainda em `PENDING_INFO_PROGRAMS`.
4. Execute `npm test`, `npm run build` e `npm run test:browser`, e atualize a seção 1 deste arquivo.
