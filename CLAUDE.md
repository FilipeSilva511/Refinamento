# Repositório: Refinamento — Modelagem Hidráulica EPANET (CAESB/DF)

## Contexto e Propósito

Scripts Python/Jupyter para suporte ao refinamento de modelos hidráulicos de abastecimento de água operados pela **CAESB** no Distrito Federal. O objetivo é transformar dados brutos de três fontes distintas (GIS, faturamento, telemetria de campo) em arquivos de entrada para o simulador hidráulico **EPANET**, cobrindo 8 sistemas de distribuição.

**Sistemas cobertos:**

| Sigla | Sistema |
|---|---|
| AGQ / AGC | Água Quente |
| BRZ | Brazlândia |
| GAM | Gama |
| PRN / ITP | Paranoá-Itapoã |
| RCE / RF2 | Recanto das Emas / Riacho Fundo II |
| SAM | Samambaia |
| SBS | São Sebastião |
| VCP | Vicente Pires |

---

## Estrutura de Diretórios

```
Refinamento/
├── [9 notebooks .ipynb]          ← scripts principais
│
├── Rede bruta/                   ← exportações GIS da rede de tubulações
│   ├── Agua Quente/
│   ├── Brazlândia/
│   ├── Paranoá-Itapoã/
│   ├── Recanto_Riacho2/Reborn/
│   ├── São Sebastião/
│   └── Vicente/
│
├── Rede tratada/                 ← OUTPUT de Rede.ipynb
│   ├── Agua Quente/
│   ├── Brazlândia/
│   ├── Gama/
│   ├── Paranoá-Itapoã/
│   ├── Recanto_riacho2/Reborn/
│   ├── São Sebastião/
│   └── Vicente/
│
├── Demanda bruta/                ← cadastro de ligações + faturamento
│   ├── Agua Quente/
│   ├── Brazlândia/
│   ├── Paranoá-Itapoã/
│   ├── Recanto Riacho 2/Reborn/
│   ├── Samambaia/
│   ├── São Sebastião/
│   └── Vicente/
│
├── Demanda tratada/              ← OUTPUT de Demanda.ipynb
│   ├── Agua quente/
│   ├── Brazlândia/
│   ├── Gama/
│   ├── Paranoá-Itapoã/
│   ├── Recanto_riacho2/
│   ├── São Sebastião/
│   └── Vicente/
│
├── Extrator de arquivos/         ← dados de telemetria HTML → Excel
│   ├── Entrada/                  ← HTMLs brutos por sistema
│   └── Saida/                    ← Excel extraídos + shapefiles
│
├── Atualização/                  ← novas ligações e nós para incorporação
│   └── Recanto Riacho 2/
│
├── Calibração/                   ← OUTPUT .txt/.dat para calibração EPANET
│   ├── Agua Quente/
│   ├── Brazlândia/
│   ├── Gama/
│   ├── Paranoá-Itapoã/
│   ├── Recanto_Riacho2/
│   ├── Samambaia/
│   └── Vicente Pires/
│
├── Padrão de consumo/            ← OUTPUT .pat de demanda por instrumento
│   ├── Agua Quente/Padrões criados/
│   ├── Brazlândia/
│   ├── Gama/
│   ├── Paranoá - Itapoã/
│   ├── Recanto_riacho2/Padrões criados/
│   ├── Samambaia/
│   └── Vicente/
│
├── Padrão VRPs_Nivel/            ← OUTPUT .txt/.pat de VRPs e nível
│   ├── Agua Quente/
│   ├── Brazlândia/
│   ├── Gama/
│   ├── Paranoá-Itapoã/
│   ├── Recanto-Riacho2/
│   ├── Samambaia/
│   └── Vicente/
│
├── Cavitação/                    ← análise de cavitação
│   ├── Agua Quente/
│   ├── Paranoa/
│   ├── Recanto Riacho/
│   └── Vicente/
│
├── Criando arquivo EPANET/       ← OUTPUT .inp EPANET
│   ├── Arquivos de entrada/      ← inputs intermediários por sistema
│   └── Epanet/                   ← .inp finais
│       ├── Agua Quente/
│       ├── Brazlândia/
│       ├── Esgoto/
│       ├── Gama/
│       ├── Paranoá-Itapoã/
│       ├── Recanto_riacho2/
│       ├── São Sebastião/
│       └── Vicente/
│
├── Repositório/                  ← arquivos auxiliares, intermediários, análises
├── Gráficos/                     ← PDFs e imagens de gráficos gerados
│
├── Tabela Rugosidade x Idade - FF.xlsx   ← tabela H-W ferro fundido (Azevedo Neto)
├── Diametro interno.xlsx                 ← DN → DI por material
└── Diametro e Materias comerciais.xlsx   ← diâmetros comerciais válidos
```

---

## Pipeline de Execução

```
FONTES DE DADOS
┌─────────────────┬─────────────────────┬──────────────────────────┐
│ GIS (Excel)     │ Faturamento (Excel)  │ Telemetria SCADA (HTML)  │
└────────┬────────┴──────────┬──────────┴──────────────┬───────────┘
         │                   │                          │
         ▼                   ▼                          ▼
    Rede.ipynb          Demanda.ipynb             Extrator.ipynb
         │                   │                          │
         ▼                   ▼                          ├──→ Calibração.ipynb ──→ .txt/.dat
  Rede tratada/        Demanda tratada/           │
  *.xlsx               *.xlsx                    ├──→ Padrão de consumo e vazão.ipynb ──→ .pat
         │                   │                   │
         │              Atualizações.ipynb        └──→ Padrão VRPs e Nivel.ipynb ──→ .txt/.pat
         │                   │                         │
         └──────────┬────────┘                         └──→ Cavitação.ipynb ──→ gráficos/PDF
                    │
                    ▼
           Criando simulação.ipynb
                    │
                    ▼
              *.inp (EPANET)
```

**Ordem obrigatória de execução (para um sistema completo):**
1. `Extrator.ipynb` — converte HTMLs de campo para Excel
2. `Rede.ipynb` — processa rede bruta GIS → rede tratada com rugosidades
3. `Demanda.ipynb` — processa ligações + faturamento → demanda por nó
4. `Atualizações.ipynb` — incorpora dados mais recentes (opcional, quando há reborn)
5. `Criando simulação.ipynb` — gera `.inp` EPANET
6. `Calibração.ipynb` — gera arquivos de calibração
7. `Padrão de consumo e vazão.ipynb` — gera padrões `.pat`
8. `Padrão VRPs e Nivel.ipynb` — gera padrões de nível e VRPs

---

## Notebooks — Documentação Detalhada

---

### 1. `Rede.ipynb` — Tratamento da Rede de Tubulações

**Propósito:** Recebe exportação GIS de tubulações e produz tabela pronta para EPANET com rugosidades Hazen-Williams corretas por material e idade.

**Entradas:**
- `Tabela Rugosidade x Idade - FF.xlsx` — coeficiente C por (Diâmetro × Idade) para Ferro Fundido, extraído do Manual de Hidráulica (Azevedo Neto)
- `Rede bruta/{sistema}/*.xlsx` — rede GIS com colunas: `material`, `diameter`, `Shape__Len`, `rugosidade`, `dataimplan`, `creationda`, `X_INI`, `Y_INI`, `X_FIM`, `Y_FIM`
- `Diametro interno.xlsx` — mapeamento Diâmetro Nominal → Diâmetro Interno por material
- `Diametro e Materias comerciais.xlsx` — lista de diâmetros comercialmente válidos por material

**Saídas:**
- `Rede tratada/{sistema}/*.xlsx` — rede tratada com coluna `rugosidade final` calculada

**Lógica passo a passo:**

1. **Preparação da tabela de rugosidade:**
   - Lê `Tabela Rugosidade x Idade - FF.xlsx` (formato: linhas = idades em anos, colunas = diâmetros em mm)
   - Aplica `pd.melt()` → transforma em tabela longa: `Idade (anos)`, `Diametro`, `Rugosidade1`

2. **Carregamento e limpeza da rede:**
   - Remove colunas desnecessárias do GIS (metadados administrativos, GUIDs)
   - Mantém: `codunidade`, `material`, `diameter`, `Shape__Len`, `rugosidade`, `dataimplan`, `creationda`, `X_INI`, `Y_INI`, `X_FIM`, `Y_FIM`

3. **Tratamento de diâmetros internos:**
   - Lê tabela DN × DI por material
   - Cria tabela expandida (todos os DN intermediários) com `groupby().apply()`
   - Interpola DI para DN não tabelados: `interpolate()`
   - Materiais cobertos: Ferro Dúctil (FF), PVC/DEFoFo (PVC DEFOFO), PEAD, PVC
   - Exporta `Diametros Internos Final.xlsx`

4. **Cálculo de idade:**
   ```python
   def calcular_idade(dataimplan):
       hoje = datetime.now()
       return hoje.year - dataimplan.year - ((hoje.month, hoje.day) < (dataimplan.month, dataimplan.day))
   ```
   - Fallback: se `dataimplan` for nulo, inválido ou anterior a 1950, usa `creationda`
   - Coluna intermediária: `datatratada` com data validada

5. **Discretização para lookup:**
   - `Diametro_f` = arredonda para múltiplo de 50, mínimo 100: `((Diametro - 100 + 25) // 50) * 50 + 100`
   - `Idade` = arredonda para múltiplo de 5: `(Idade_anos + 2) // 5 * 5`

6. **Merge assimétrico com tabela H-W:**
   ```python
   df_merged = pd.merge_asof(rede, df, on='Idade', by='Diametro_f', direction='nearest')
   ```

7. **Aplicação seletiva da rugosidade:**
   ```python
   df_merged['rugosidade final'] = np.where(
       df_merged['material'] == 'FF',
       df_merged['Rugosidade1'],  # H-W calculada por idade/diâmetro
       df_merged['rugosidade']    # valor original do GIS para outros materiais
   )
   ```

8. **Validação comercial:**
   - Anti-join contra tabela comercial → exporta diâmetros não comerciais para revisão

**Modelo técnico:** Hazen-Williams com C tabelado por material (FF) e fixo do GIS (PVC, PEAD, etc.)

**Materiais no sistema:**
- `FF` — Ferro Fundido (rugosidade calculada por idade)
- `PVC` — PVC rígido (C fixo ~132.5)
- `PEAD` — Polietileno de Alta Densidade (C fixo ~140)
- `PVC DEFOFO` — PVC com junta de borracha (C fixo ~132.5)

---

### 2. `Demanda.ipynb` — Alocação de Demanda nos Nós

**Propósito:** Notebook multiuso (451 células) que cobre múltiplos sistemas com variações metodológicas. Recebe cadastro de ligações e dados de faturamento, aloca consumo aos nós da rede e distribui perdas físicas.

**Entradas:**
- `Demanda bruta/{sistema}/Ligacoes_*.xlsx` — cadastro de ligações com: `INSCRICAO_`, `Input_FID` (nó da rede), `RADESC`, `SITUACAO_1`, `TIPOAGRUPA`, `POINT_X`, `POINT_Y`
- `Demanda bruta/{sistema}/Dados de Volume Consumido*.xlsx` — histórico de faturamento: `CO_INSCRICAO_IMOVEL`, `VOLUME_CONSUMIDO_TOTAL` (m³/mês)
- `Demanda bruta/{sistema}/Conserto_*.xls` — ordens de serviço de conserto de vazamento: `Input_FID`, `Join_Count`
- `Demanda bruta/{sistema}/Nos_*.xlsx` — nós da rede com: `NODENUM`, `ELEVATION`, `Sistema`, `Localidade`, `RAP`, `UDA`, `DMC`, `VRP`

**Saídas:**
- `Demanda tratada/{sistema}/*.xlsx` — nós com colunas: `NODENUM`, `Consumo` (L/s), `perda_ajustada` (L/s), `Demanda` (L/s), metadados topológicos

**Lógica passo a passo:**

1. **Carregamento e filtragem do cadastro:**
   - Remove ligações do tipo `Agrupada` (são contabilizadas em outras)
   - Filtra por RA: remove ligações de RAs fora do sistema modelado (endereços cadastrados erroneamente)
   - Preenche `INSCRICAO_` nula com 0, converte para int

2. **Processamento do consumo:**
   ```python
   # Média do volume mensal por inscrição
   Consumo_agrupado = df_faturamento.groupby('CO_INSCRICAO_IMOVEL')['VOLUME_CONSUMIDO_TOTAL'].mean()
   
   # Merge por inscrição (left_on='INSCRICAO_', right_on='CO_INSCRICAO_IMOVEL')
   
   # Conversão m³/mês → L/s
   db['Consumo'] = db['VOLUME_CONSUMIDO_TOTAL'] * 1000 / (30 * 24 * 60 * 60)
   ```

3. **Tratamento CANF (Consumo Atribuído Não Faturado):**
   - Identifica ligações sem situação definida (`Situacao == 'CANF'` ou campo vazio)
   - Distribui demanda total CANF uniformemente:
     - RCE/RF2: `demanda_individual = 17.43 / n_canf`
     - AGQ: `demanda_individual = 1.31 / n_canf`
   - Cria coluna `Consumo CANF` separada

4. **Redistribuição de nós concentradores:**
   - Detecta `Input_FID` com excesso de ligações (erros de georreferenciamento GIS)
   - Função `corrigir_nos()`: busca o `Input_FID` mais frequente em endereços vizinhos e re-atribui
   - Usa prefixo de logradouro para match semântico de endereços

5. **Inscrições incorretas:**
   - Lê lista de inscrições com georreferenciamento errado
   - Zera `Consumo_Original` dessas inscrições antes de agregar

6. **Agregação por nó:**
   ```python
   soma_por_fid = db_final.groupby('Input_FID')[['Consumo_Original', 'Consumo CANF', 'Consumo']].sum()
   ```

7. **Distribuição de perda física:**

   **Metodologia padrão (uniforme com pesos por consertos):**
   ```python
   perda_base = (macro_medido - consumo_total_micro) / n_nos
   ```
   - Peso por nó = normalização linear do número de consertos de vazamento
   - Nós sem consertos recebem `perda_ajustada = 0`
   - Nós com consertos recebem proporcionalmente mais perda

   **Metodologia por DMC (Paranoá-Itapoã):**
   ```python
   # Cada DMC tem perda calculada individualmente
   perda_dmc1 = macro_dmc1 - micro_dmc1
   perda_dmc2 = macro_dmc2 - micro_dmc2
   # ... distribuída uniformemente pelos nós de cada DMC
   ```
   - Padrão de consumo é atribuído por DMC: `VZ1.DMC.PRN.001` a `.004`

   **Metodologia por UDA (Gama):**
   ```python
   # Thiessen: cada ligação tem um peso de área de influência
   db_uda['perda'] = (macro_uda - micro_uda) / len(db_uda)
   ```

   **Metodologia avançada com classificação de OSM (Vicente Pires):**
   ```python
   constante_servico = {
       'cavalete': 1.54,
       'ramal': 13.16,
       'outros': 0.07
   }
   # Classifica cada OS por código e aplica constante proporcional
   ```

8. **Distribuição de consumo para setores sem nó próximo:**
   - Setores como "Guarapari 2", "R Rocio", "Salomão Elias" recebem consumo distribuído uniformemente pelos nós do setor via `mapa_consumo` hardcoded

9. **Merge final com tabela de nós:**
   - `Nos_final = pd.merge(df, Nos, on='NODENUM', how='right')`
   - `Demanda = Consumo + perda_ajustada`
   - `Nos_final['Demanda'].fillna(0)` — nós sem ligações recebem demanda zero

10. **Conversão de coordenadas (diagnóstico):**
    - Usa `pyproj` para converter SIRGAS 2000 / UTM 23S (EPSG:31983) → WGS84 geográfico (EPSG:4674)
    - Gera mapa Folium para visualização de nós problemáticos

**Valores de referência por sistema:**

| Sistema | Macro (L/s) | CANF (L/s) | Metodologia |
|---|---|---|---|
| Água Quente | 24.69 | 1.31 | Uniforme + consertos |
| Paranoá-Itapoã | por DMC (14.42/25.70/34.97/30.75) | — | Por DMC |
| Recanto/RF2 | 472.04 | 17.43 | Uniforme + consertos |
| Gama | por UDA (115.46/71.10/38.64) | — | Por UDA (Thiessen) |

---

### 3. `Extrator.ipynb` — Extrator de Dados de Telemetria

**Propósito:** Converte relatórios HTML exportados do sistema SCADA da CAESB em Excel estruturado. Também converte planilhas de consertos em Shapefiles GIS.

**Entradas:**
- `Extrator de arquivos/Entrada/{sistema}/Pressão/*.html` — relatórios HTML de pressão
- `Extrator de arquivos/Entrada/{sistema}/Vazão/*.html` — relatórios HTML de vazão
- `Extrator de arquivos/Entrada/{sistema}/Conserto/*.xlsx` — planilhas de consertos com lat/lon

**Saídas:**
- `Extrator de arquivos/Saida/Pressão/{sistema}/*.xlsx` — pressão estruturada
- `Extrator de arquivos/Saida/Vazão/{sistema}/*.xlsx` — vazão estruturada
- `Extrator de arquivos/Saida/Camada/{sistema}/*.shp` — shapefile de consertos

**Formato HTML de entrada:** O HTML possui `<table id="customers">` com linhas de dados. Cada arquivo HTML corresponde a um instrumento.

**Modos de extração:**

**Pressão (3 colunas):**
```python
df = pd.DataFrame(data, columns=["Data/Hora", "Pressão 1", "Pressão 2"])
```

**Vazão (2 colunas):**
```python
df = pd.DataFrame(data, columns=["Data/Hora", "Vazão"])
```

**Conversão para Shapefile (consertos):**
```python
geometry = [Point(xy) for xy in zip(df["LONGITUDE"], df["LATITUDE"])]
gdf = gpd.GeoDataFrame(df, geometry=geometry)
gdf.set_crs(epsg=4326, inplace=True)
gdf.to_file("*.shp")
```

**Biblioteca:** `beautifulsoup4` com encoding `latin1` (padrão dos relatórios CAESB)

---

### 4. `Atualizações.ipynb` — Atualização Incremental de Nós e Demanda

**Propósito:** Incorpora novas ligações (geradas após o modelo base) e atualiza dados de consumo com faturamento mais recente. Específico para o sistema Recanto das Emas / Riacho Fundo II (RCE/RF2).

**Entradas:**
- `Demanda tratada/Recanto_riacho2/Inscrição Sem perda.xlsx` — base existente (49.709 ligações)
- `Atualização/Recanto Riacho 2/Ligacao_RCE_reborn.xlsx` — novas ligações (1.577 registros)
- `Demanda bruta/Recanto Riacho 2/Reborn/Dados de volume consumido RCE e RF2.xlsx` — faturamento recente (~789.800 registros)
- `Atualização/Recanto Riacho 2/Conserto_RCE_reborn.xlsx` — consertos de vazamento (1.405 registros)
- `Atualização/Recanto Riacho 2/Nos_RCE_atualização.xlsx` — tabela de nós atualizada (16.614 nós)

**Saídas:**
- `Atualização/Recanto Riacho 2/Nos atualizados RCE RF2.xlsx` — 16.614 nós com demanda atualizada

**Lógica:**
1. Concatena base existente com novas ligações (51.286 total)
2. Filtra faturamento apenas para período 2026 (`str[:4] == '2026'`)
3. Agrupa consumo por inscrição (média mensal)
4. Merge: atualiza `VOLUME_CONSUMIDO_TOTAL` com dados 2026
5. Converte: `Consumo = VOLUME_CONSUMIDO_TOTAL * 1000 / (30 * 24 * 60 * 60)` L/s
6. CANF: 17.43 L/s / 1.075 CANF ≈ 0.0162 L/s/ligação
7. Processa consertos por nó: `groupby('Input_FID').size()`
8. Distribui perda ponderada por número de consertos
9. Merge com nós (16.614 registros, right join)
10. Padroniza `NODENUM` como string, remove `.0` de floats convertidos

**Verificação de consistência:**
```
Soma da Demanda em df: 472.04
Soma da Demanda em Nos_final: 471.96
NODENUM não encontrados em Nos: ['13543', '13544', '16517', '7252', '7616']
```

---

### 5. `Criando simulação.ipynb` — Gerador de Arquivo EPANET (.inp)

**Propósito:** Monta o arquivo `.inp` do EPANET a partir das tabelas de rede e nós tratados, realizando junção espacial para conectar tubulações aos nós.

**Entradas:**
- `Rede tratada/{sistema}/*.xlsx` — rede com rugosidades e coordenadas
- `Demanda tratada/{sistema}/*.xlsx` — nós com `NODENUM`, `COTA`, `CONS_LPS`, `X_COORD`, `Y_COORD`

**Saídas:**
- `Criando arquivo EPANET/Epanet/{sistema}/*.inp` — arquivo EPANET completo

**Junção espacial (etapa crítica):**
```python
# Coordenadas arredondadas a 4 casas decimais
Rede["X_INI"] = Rede["X_INI"].apply(lambda x: round(x, 4))
Nos["X_COORD"] = Nos["X_COORD"].apply(lambda x: round(x, 4))

# Match por coordenadas exatas
rede_nodenum_inicial = pd.merge(
    Rede, Nos,
    left_on=['X_INI', 'Y_INI'],
    right_on=['X_COORD', 'Y_COORD'],
    how='left'
).rename(columns={'NODENUM': 'NODENUM_INICIAL'})

rede_nodenum_final = pd.merge(
    rede_nodenum_inicial, Nos,
    left_on=['X_FIM', 'Y_FIM'],
    right_on=['X_COORD', 'Y_COORD'],
    how='left'
).rename(columns={'NODENUM': 'NODENUM_FINAL'})
```

**Formato do arquivo `.inp` gerado:**
```
[JUNCTIONS]
;ID  Elev  Demand
0 1253.79 0.00
1 1253.38 0.00
...

[PIPES]
;ID  Node1  Node2  Length  Diameter  Roughness
0 1073 1094 1.22 50 130
1 1094 1046 2.17 50 130
...

[COORDINATES]
;Node  X  Y
0 176550.9344 8233894.0
...

[OPTIONS]
Units               LPS
Headloss            H-W
Duration            24.000000 Hours
Hydraulic Timestep  1.000000 Hours
Pattern Timestep    1.000000 Hours
...
```

**Configuração padrão EPANET:**
- Unidades: LPS (litros por segundo)
- Fórmula de perda de carga: Hazen-Williams
- Duração: 24 horas
- Timestep hidráulico: 1 hora
- Padrão de demanda: `Consumo`
- Multiplicador de demanda: 1.0

**Suporte a UDAs:** Há código comentado para filtrar por UDA antes de gerar o `.inp`:
```python
# Nos = Nos[Nos['UDA']=='UDA.GAM.004']
```

---

### 6. `Calibração.ipynb` — Geração de Arquivos de Calibração

**Propósito:** Processa dados de campo de múltiplos instrumentos de pressão e vazão, trata outliers, calcula médias horárias e gera arquivos de calibração no formato EPANET.

**Entradas:**
- `Extrator de arquivos/Saida/{tipo}/{sistema}/*.xlsx` — dados extraídos de pressão/vazão
- Até 35 instrumentos por execução (`df1` a `df35`)

**Saídas:**
- `Calibração/{sistema}/Calibração Pressão *.txt` — pressões horárias por instrumento
- `Calibração/{sistema}/Calibração Vazão *.txt` — vazões horárias por instrumento
- `Calibração/{sistema}/Calibração Pressão *.dat` — formato alternativo (Samambaia)

**Formato do arquivo de calibração:**
```
PM.VRP.VCP.001 00:00 87.18
               01:00  88.18
               02:00  88.77
               ...
               23:00  86.16

PM.VRP.VCP.002 00:00 38.10
               01:00  38.83
```

**Pipeline de tratamento:**

1. **Carregamento:** Lê cada instrumento em `df1..dfN`, adiciona coluna `Nome`
2. **Padronização de colunas:** Renomeia para `Data/Hora`, `MED`, `MED2` (pressão montante/jusante)
3. **Filtragem temporal:** Aplica recorte de período (configurado por data de início/fim)
4. **Dicionário de DataFrames:** `dfs_dict = {'df1': df1, ...}`
5. **Tratamento de zeros:** Remove registros onde `MED == 0`
6. **Remoção de outliers em 2 passes:**
   - Passe 1 (IQR): `limites = Q1 - 1.5*IQR ... Q3 + 1.5*IQR`
   - Passe 2 (σ): Remove além de ±3 desvios padrão
7. **Média horária:** `groupby('Hora')['MED'].mean()`
8. **Filtragem de horas cheias:** `Hora.str.endswith(':00')`
9. **Geração do TXT:** Formata no padrão EPANET com nome do instrumento + hora + valor

**Análise VRP (padrão de pressão):**
- Calcula média por hora para montante (`PM.VRP.*`) e jusante
- Análise dia (6h-22h) vs noite (22h-6h)
- Exporta para `Calibração/{sistema}/Montante VRPs.xlsx`

---

### 7. `Padrão de consumo e vazão.ipynb` — Padrões de Demanda EPANET

**Propósito:** Cria padrões de consumo horário (`.pat`) por instrumento de macromedição para uso no EPANET. Inclui processo de calibração iterativa por minimização.

**Entradas:**
- `Extrator de arquivos/Saida/Vazão/{sistema}/*.xlsx` — séries de vazão por instrumento
- Até 9 instrumentos por execução

**Saídas:**
- `Padrão de consumo/{sistema}/Padrão {instrumento}.pat` — padrão normalizado
- `Padrão de consumo/{sistema}/{instrumento}.txt` — formato alternativo (calibração)

**Formato do arquivo `.pat`:**
```
EPANET Pattern Data
VZ1.DMC.SAM.005
0.69    ← fator hora 0h
0.43    ← fator hora 1h
0.28    ← fator hora 2h
...
0.88    ← fator hora 23h
```
(24 valores, um por linha, representando Q_hora / Q_média)

**Pipeline:**

1. **Carregamento:** `df1..df9` por instrumento de macromedição
2. **Padronização:** Colunas → `Data/Hora`, `MED`
3. **Filtragem temporal:** Período configurável
4. **Tratamento de unidades:** Remove " l/s" da string quando necessário
5. **Tratamento de outliers:** IQR
6. **Análise temporal mensal:** `groupby('mes')` para comparativo macro vs micro
7. **Média horária:** `groupby('Hora')['MED'].mean()`
8. **Normalização:**
   ```python
   df['Padrão'] = df['MED'] / df['MED'].mean()
   ```
9. **Geração do `.pat`:** Escreve header + nome + 24 valores

**Calibração por minimização (`scipy.optimize`):**
```python
from scipy.optimize import minimize

# Objetivo: minimizar erro quadrático entre pressão simulada e observada
def objetivo(padrão):
    pressao_simulada_nova = simular_epanet(padrão)
    return np.sum((pressao_simulada_nova - pressao_observada) ** 2)

resultado = minimize(objetivo, padrão_inicial, method='Nelder-Mead')
```

**Suavização de padrão:**
- `uniform_filter1d` (scipy) para suavizar padrão ajustado
- Restrição: soma dos fatores = 24 (normalização)

**Comparativo macro vs micro:**
- Lê volume faturado mensal (`Dados de volume consumido`)
- Compara com medição de macrômetro por mês
- Gráfico de tendência: linha do macro vs barras do micro

---

### 8. `Padrão VRPs e Nivel.ipynb` — Padrões de Nível e Pressão de VRPs

**Propósito:** Cria padrões temporais de nível de reservatório e de pressão de VRPs para representar boundary conditions no EPANET.

**Entradas:**
- Dados de nível de câmaras de reservatório (Excel/CSV)
- Dados de pressão de VRPs

**Saídas:**
- `Padrão VRPs_Nivel/{sistema}/*.txt` — padrão de pressão de VRPs (formato calibração)
- `Padrão VRPs_Nivel/{sistema}/*.pat` — padrão de nível de reservatório
- `Padrão VRPs_Nivel/{sistema}/Media*.xlsx` — médias horárias de pressão/nível

**Formato `.txt` (VRPs):**
```
VRP.BRZ.001 00:00 XX.XX
             01:00  XX.XX
             ...
```

**Formato `.pat` (nível de reservatório):**
```
EPANET Pattern Data
Padrão de Nivel RAP.RCE.001
1.001982    ← fator hora 0h
1.002235    ← fator hora 1h
...
```

**Cálculo do padrão de nível:**
```python
# Parâmetros do reservatório
Cota_extravazor = 1266.5   # cota da borda (m)
Nivel_max = 5              # nível máximo da câmara (m)
Cota_solo = Cota_extravazor - Nivel_max   # cota do fundo = 1261.5

# Cota real = fundo + nível medido
df['Cota real'] = Cota_solo
df['Cota reservatório + Nivel'] = (df['Cota real'] + df['MED']).round(2)

# Padrão normalizado
df['Padrão'] = df['Cota reservatório + Nivel'] / df['Cota real']
```

**Análise dia/noite:**
```python
dia = df[(df["Hora"] >= 6) & (df["Hora"] < 22)]
noite = df[(df["Hora"] >= 23) | (df["Hora"] < 6)]
```

---

### 9. `Cavitação.ipynb` — Análise de Cavitação em VRPs

**Propósito:** Verifica risco de cavitação em VRPs (Válvulas Redutoras de Pressão) para diferentes cenários de operação.

**Entradas:**
- `Extrator de arquivos/Saida/Vazão/{sistema}/*.xlsx` — série de vazão por VRP
- `Repositório/{sistema}/PLANILHA PARA ESTUDO DE PERDA DE CARGA.xlsx` — resultados EPANET com pressões simuladas
- `Cavitação/Tabela cavitação.xlsx` — limite de cavitação por diâmetro e modelo de válvula
- `Cavitação/{sistema}/Entrada/Cav *.xlsx` — dados de cavitação por cenário (abas = VRPs)

**Saídas:**
- `Cavitação/{sistema}/Graficos/*.png` — gráficos pressão-cavitação por VRP
- `Cavitação/{sistema}/Saida/*.xlsx` — resultados tabelados
- `Cavitação/{sistema}/Tabela/Resultado*.xlsx` — tabela de dimensionamento
- PDF via `reportlab` (tabela de resultados)

**Modelos implementados:**

**1. Velocidade no tubo:**
```python
Q_m3s = MED_lps / 1000
Diametro_m = Diametro_mm / 1000
Area_m2 = np.pi * (Diametro_m / 2) ** 2
Velocidade = Q_m3s / Area_m2   # m/s
```

**2. Coeficiente de vazão Cv:**
```python
vz_m3h = Vz_lps * 3.6
delta_p_kgfcm2 = (P_mont - P_jus) * 0.0980665   # mca → kgf/cm²
Cv = vz_m3h / np.sqrt(delta_p_kgfcm2)
```

**3. Lookup de cavitação:**
- Compara Cv calculado com Cv crítico da tabela por diâmetro
- Pontos críticos: 3h (madrugada = vazão mínima) e 12h (pico)

**Automação multiplanilha:**
```python
xls = pd.ExcelFile('Cav Cenario 1.xlsx')
for aba in xls.sheet_names:
    # Cada aba = uma VRP
    cv = pd.read_excel(..., sheet_name=aba)
    # Extrai Hora, P_mont, P_jus, Vz_lps
    # Calcula Cv e analisa cavitação
    # Gera gráfico comparativo 3h vs 12h
```

**Análise de cenários:**
- "Novas VRPs" vs configuração atual
- Divide Excel por abas com/sem sufixo "nova"
- Gráficos side-by-side para comparação de cenários

---

## Formatos de Arquivo

### Arquivos de Entrada EPANET (`.inp`)
Texto em formato fixo com seções delimitadas por `[NOME_SECAO]`:
```
[JUNCTIONS]
;ID  Elev  Demand  Pattern
0    1253.79  0.00
...

[PIPES]
;ID  Node1  Node2  Length  Diameter  Roughness  Minor_Loss  Status
0    1073   1094   1.22    50        130         0           Open
...

[COORDINATES]
;Node  X  Y
0  176550.9344  8233894.23
...

[OPTIONS]
Units    LPS
Headloss H-W
...
```

### Arquivos de Padrão (`.pat`)
```
EPANET Pattern Data
{nome_padrão}
{fator_hora_0}
{fator_hora_1}
...
{fator_hora_23}
```

### Arquivos de Calibração (`.txt`)
```
{ID_instrumento} {HH:MM} {valor}
                 {HH:MM}  {valor}
                 ...
{próximo_instrumento} {HH:MM} {valor}
```

### Arquivos de Calibração Samambaia (`.dat`)
Mesmo formato dos `.txt`, apenas extensão diferente.

---

## Convenções de Nomenclatura de Instrumentos

Os instrumentos seguem a convenção CAESB:

```
{TIPO}.{SISTEMA}.{NUMERO}
```

| Prefixo | Tipo de Instrumento |
|---|---|
| `VRP` | Válvula Redutora de Pressão |
| `VZ1` | Vazão (medição primária) |
| `PM1`, `PM2`, `PM3` | Ponto de Medição de Pressão |
| `DMC` | Distrit de Medição e Controle |
| `UDA` | Unidade de Análise |
| `RAP` | Reservatório de Apoio |
| `REL` | Reservatório Elevado |
| `ERE` | Estação de Recalque |
| `EBO` | Estação Booster |
| `AAT` | Adutora de Água Tratada |
| `SAT` | Setor de Abastecimento |
| `DMC` | Distrito de Medição e Controle |

Exemplos: `VZ1.DMC.SAM.005`, `PM1.UDA.BRZ.001`, `VRP.VCP.013`

---

## Bibliotecas e Dependências

```python
# Processamento de dados
pandas       # DataFrame, leitura Excel/CSV
numpy        # operações vetoriais, interpolação

# Visualização
matplotlib   # gráficos estáticos, PdfPages
plotly       # gráficos interativos (px.line)
seaborn      # gráficos estatísticos

# Geoespacial
geopandas    # GeoDataFrame, Shapefile
shapely      # geometrias (Point, etc.)
pyproj       # conversão de sistemas de coordenadas (EPSG:31983 ↔ EPSG:4674)
folium       # mapas interativos para diagnóstico

# Extração de dados
beautifulsoup4  # parse de HTML dos relatórios SCADA

# Otimização
scipy.optimize  # minimize (calibração de padrões)
scipy.ndimage   # uniform_filter1d (suavização)

# Utilitários
tqdm         # barras de progresso
PIL (Pillow) # manipulação de imagens para overlay em gráficos

# Geração de relatórios
reportlab    # PDF com tabelas de cavitação (SimpleDocTemplate, Table)
openpyxl     # escrita de Excel (backend do pandas)
```

---

## Sistemas de Coordenadas

| CRS | EPSG | Uso |
|---|---|---|
| SIRGAS 2000 / UTM Zona 23S | 31983 | Coordenadas X/Y nos dados GIS (metros) |
| SIRGAS 2000 geográfico | 4674 | lat/lon para visualização e shapefiles |
| WGS84 | 4326 | Shapefiles de consertos (lat/lon) |

---

## Problemas Conhecidos e Limitações

### Problemas Técnicos

1. **Caminhos Windows hardcoded:**
   - Todos os caminhos usam `\\` (ex: `'Rede bruta\\Recanto_Riacho2\\arquivo.xlsx'`)
   - Não funciona em Linux/Mac sem ajuste manual
   - Workaround: executar no mesmo diretório onde o notebook está ou usar `pathlib.Path`

2. **Junção espacial por float:**
   - Tubulações conectam a nós por coordenadas arredondadas a 4 casas decimais
   - Qualquer discrepância GIS quebra o join silenciosamente (produz `NODENUM = NaN`)
   - Risco: exportações GIS diferentes podem ter precisão ligeiramente diferente

3. **`FutureWarning` do pandas 3.0:**
   - `.fillna(inplace=True)` e `groupby().apply()` com grupos incluídos geram warnings
   - Funcionam agora mas quebrarão no pandas 3.0
   - Correção: substituir por `df[col] = df[col].fillna(valor)` e `include_groups=False`

4. **Células órfãs e código morto:**
   - `para` solitário (cell [63] em `Calibração.ipynb`) — SyntaxError se executado
   - Extensos blocos comentados em cada notebook (experimentos anteriores)
   - Referências a variáveis de células fora de sequência

5. **Duplicação de diretório com/sem acento:**
   - `Cavitacao/` (sem acento, contém análises Vicente antigas)
   - `Cavitação/` (com acento, diretório principal ativo)
   - Risco de confusão sobre qual está atualizado

6. **Sem verificação de conectividade:**
   - `Criando simulação.ipynb` não verifica se todos os nós têm pelo menos 1 tubulação
   - Nós isolados no `.inp` causam erro de convergência no EPANET

7. **Variáveis numéricas CANF hardcoded:**
   - `17.43 L/s` para RCE/RF2, `1.31 L/s` para AGQ — sem documentação de origem
   - Devem ser atualizados manualmente a cada ciclo de modelagem

8. **Coluna `ID` duplicada:**
   - Em alguns estados de `rede_completa`, a coluna `ID` aparece duas vezes (artefato de merges)
   - Contornado por `reset_index()` antes do merge

### Limitações Metodológicas

1. **Sem automação de atualização macro:**
   - Valores de macro (L/s por sistema) são inseridos manualmente no notebook
   - Não há leitura automática do histórico de macromedição

2. **Padrão de consumo não vinculado automaticamente ao `.inp`:**
   - Os `.pat` são gerados separadamente; a vinculação ao `.inp` é manual no EPANET GUI

3. **Sem teste de balanço hídrico automatizado:**
   - Não há verificação programática de que `sum(Demanda) ≈ Macro` após processamento

4. **Um notebook por ciclo, não por sistema:**
   - Os notebooks reutilizam código para sistemas diferentes apenas por troca manual de caminhos
   - Não há parametrização por sistema

---

## Ordem de Execução Recomendada (Por Sistema)

```
Para um novo ciclo de modelagem do sistema X:

1. Atualizar arquivos em Demanda bruta/X/ com novos dados de faturamento
2. Rodar Extrator.ipynb → gera Excel em Extrator de arquivos/Saida/
3. Rodar Rede.ipynb → gera Rede tratada/X/
4. Rodar Demanda.ipynb (seção do sistema X) → gera Demanda tratada/X/
5. [Opcional] Rodar Atualizações.ipynb se houver dados reborn
6. Rodar Criando simulação.ipynb → gera Criando arquivo EPANET/Epanet/X/
7. Rodar Padrão de consumo e vazão.ipynb → gera Padrão de consumo/X/
8. Rodar Calibração.ipynb → gera Calibração/X/
9. Rodar Padrão VRPs e Nivel.ipynb → gera Padrão VRPs_Nivel/X/
10. [Opcional] Rodar Cavitação.ipynb para análise de VRPs específicas
11. Importar .inp + .pat + .txt no EPANET GUI para calibração e simulação
```

---

## Saídas de Arquivos Produzidas (Estado Atual)

### Modelos EPANET gerados:
| Sistema | Arquivo `.inp` | Status |
|---|---|---|
| Recanto/RF2 | `Epanet/Recanto_riacho2/Complemento RCE.inp` | Produzido (demanda zerada) |
| Vicente Pires | `Epanet/Vicente/Vicente RV00.inp` | Completo com demanda |
| Brazlândia | `Epanet/Brazlândia/Brazlândia.txt` | Por UDA (txt) |
| Esgoto | `Epanet/Esgoto/Simulação Esgoto.inp` | Rede de esgoto |

### Padrões produzidos:
- **Samambaia:** 8 padrões `.pat` (VZ1.AAT.SAM.010/030/050, VZ1.DMC.SAM.005/032, VZ1.VRP.SAM.001/007/014)
- **Paranoá-Itapoã:** 4 DMCs + RAP + versões ajustadas (AJ1-AJ4)
- **Recanto/RF2:** 10+ padrões incluindo ERE, AAT, DMC, SAT, EBO
- **Vicente Pires:** VRP007, VRP035, padrão de nível
- **Brazlândia:** VRP.BRZ.001-005

### Calibrações produzidas:
- **Vicente Pires:** Múltiplas versões temporais (semanal, 0104-0804, etc.)
- **Paranoá-Itapoã:** Múltiplas janelas (loggers + períodos semanais)
- **Samambaia:** Pressão + Vazão 2026 (formato `.dat`)
- **Todos os sistemas:** Pressão e Vazão finais consolidados

---

## Notas de Desenvolvimento

- Repositório em desenvolvimento ativo (commits recentes até 2026-02)
- Sistema de coordenadas GIS: SIRGAS 2000 / UTM 23S, projeção UTM zona 23S
- Nomenclatura de nós: inteiros sequenciais (0, 1, 2...) ou com prefixo "N" para novos nós
- O campo `Input_FID` nas ligações corresponde ao `NODENUM` / `FID` na tabela de nós
- `codunidade` é o identificador da unidade hidráulica no GIS da CAESB
- `Shape__Len` é o comprimento da tubulação em metros (exportado pelo GIS)
