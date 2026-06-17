# Referência de Notebooks

Documentação técnica detalhada de cada notebook — entradas, saídas, lógica interna e equações.

---

## 1. `Rede.ipynb` — Tratamento da Rede de Tubulações

**Propósito:** Recebe exportação GIS de tubulações e produz tabela com rugosidades Hazen-Williams corretas por material e idade, pronta para ingestão pelo `Criando simulação.ipynb`.

### Entradas

| Arquivo | Localização | Descrição |
|---|---|---|
| `Tabela Rugosidade x Idade - FF.xlsx` | raiz do projeto | C por (diâmetro × idade), Azevedo Neto |
| `Rede_*.xlsx` | `Rede bruta/{sistema}/` | exportação GIS com geometria e atributos |
| `Diametro interno.xlsx` | raiz do projeto | DN → DI por material |
| `Diametro e Materias comerciais.xlsx` | raiz do projeto | combinações válidas material × DN |

**Colunas obrigatórias do arquivo GIS:**

| Coluna | Tipo | Descrição |
|---|---|---|
| `codunidade` | str | identificador da unidade hidráulica no GIS |
| `material` | str | `FF`, `PVC`, `PEAD`, `PVC DEFOFO` |
| `diameter` | float | diâmetro nominal em mm |
| `Shape__Len` | float | comprimento em metros (exportado pelo GIS) |
| `rugosidade` | float | C Hazen-Williams original (GIS) |
| `dataimplan` | date | data de implantação |
| `creationda` | date | data de criação no GIS (fallback) |
| `X_INI`, `Y_INI` | float | coordenada do nó inicial (UTM 23S, metros) |
| `X_FIM`, `Y_FIM` | float | coordenada do nó final (UTM 23S, metros) |

### Saídas

| Arquivo | Localização | Descrição |
|---|---|---|
| `*.xlsx` | `Rede tratada/{sistema}/` | rede com coluna `rugosidade final` |
| `Diametros Internos Final.xlsx` | `Rede tratada/{sistema}/` | tabela DN→DI interpolada |

### Lógica Passo a Passo

#### 1. Preparação da tabela de rugosidade

```python
df = pd.read_excel("Tabela Rugosidade x Idade - FF.xlsx")
# Formato original: linhas = idades, colunas = diâmetros
df = df.melt(id_vars='Idade (anos)', var_name='Diametro', value_name='Rugosidade1')
```

#### 2. Cálculo de idade da tubulação

```python
def calcular_idade(dataimplan):
    hoje = datetime.now()
    return hoje.year - dataimplan.year - (
        (hoje.month, hoje.day) < (dataimplan.month, dataimplan.day)
    )
```

- Se `dataimplan` for nulo, inválido ou anterior a 1950 → usa `creationda`
- Coluna intermediária: `datatratada`

#### 3. Discretização para lookup

```python
# Diâmetro: arredonda para múltiplo de 50, mínimo 100
Diametro_f = ((Diametro - 100 + 25) // 50) * 50 + 100

# Idade: arredonda para múltiplo de 5
Idade_disc = (Idade_anos + 2) // 5 * 5
```

#### 4. Merge assimétrico (nearest) com tabela H-W

```python
df_merged = pd.merge_asof(
    rede.sort_values('Idade'),
    df.sort_values('Idade'),
    on='Idade',
    by='Diametro_f',
    direction='nearest'
)
```

#### 5. Aplicação seletiva por material

```python
df_merged['rugosidade final'] = np.where(
    df_merged['material'] == 'FF',
    df_merged['Rugosidade1'],   # H-W calculada (Azevedo Neto)
    df_merged['rugosidade']     # valor original do GIS
)
```

#### 6. Diâmetros internos por material

- Lê tabela DN × DI para FF, PVC DEFOFO, PEAD, PVC
- Expande com `groupby().apply()` para todos os DN intermediários
- Interpola via `interpolate()` para DN não tabelados
- Anti-join contra `Diametro e Materias comerciais.xlsx` → exporta não-comerciais para revisão

---

## 2. `Demanda.ipynb` — Alocação de Demanda nos Nós

**Propósito:** Notebook multiuso (451 células) cobrindo múltiplos sistemas. Aloca consumo faturado aos nós da rede e distribui perdas físicas com diferentes metodologias por sistema.

### Entradas

| Arquivo | Localização | Descrição |
|---|---|---|
| `Ligacoes_*.xlsx` | `Demanda bruta/{sistema}/` | cadastro de ligações com `Input_FID` e inscrição |
| `Dados de Volume Consumido*.xlsx` | `Demanda bruta/{sistema}/` | histórico de faturamento mensal |
| `Conserto_*.xls` | `Demanda bruta/{sistema}/` | ordens de serviço de reparo de vazamento |
| `Nos_*.xlsx` | `Demanda bruta/{sistema}/` | tabela de nós da rede EPANET |

**Colunas obrigatórias — Ligações:**

| Coluna | Descrição |
|---|---|
| `INSCRICAO_` | número de inscrição do imóvel |
| `Input_FID` | NODENUM do nó mais próximo (GIS snap) |
| `RADESC` | descrição da Região Administrativa |
| `SITUACAO_1` | situação da ligação (vazio = CANF) |
| `TIPOAGRUPA` | tipo de agrupamento (`Agrupada` é removida) |
| `POINT_X`, `POINT_Y` | coordenadas da ligação |

### Saídas

| Arquivo | Localização | Descrição |
|---|---|---|
| `Nos_tratados.xlsx` | `Demanda tratada/{sistema}/` | nós com `Consumo`, `perda_ajustada`, `Demanda` |
| `Inscrição Sem perda.xlsx` | `Demanda tratada/{sistema}/` | ligações individuais sem perda (para Atualizações) |

### Lógica Principal

#### 1. Carregamento e filtragem

```python
db = pd.read_excel("Demanda bruta/{sistema}/Ligacoes_{SYS}.xlsx")
db = db[~db['TIPOAGRUPA'].isin(['Agrupada'])]   # remove agrupadas
# Filtra por RA (remove ligações de RAs fora do sistema)
```

#### 2. Consumo por ligação

```python
Consumo_agrupado = Faturamento.groupby('CO_INSCRICAO_IMOVEL')['VOLUME_CONSUMIDO_TOTAL'].mean()
db = pd.merge(db, Consumo_agrupado, left_on='INSCRICAO_', right_on='CO_INSCRICAO_IMOVEL', how='left')

# Conversão m³/mês → L/s
db['Consumo'] = db['VOLUME_CONSUMIDO_TOTAL'] * 1000 / (30 * 24 * 60 * 60)
```

#### 3. CANF — Consumo Atribuído Não Faturado

```python
# Identifica ligações sem consumo definido
canf = db[db['SITUACAO_1'].isna() | (db['SITUACAO_1'] == '')]
demanda_individual = CANF_TOTAL / len(canf)   # CANF_TOTAL: 1.31 L/s (AGQ), 17.43 L/s (RCE)
db.loc[canf.index, 'Consumo CANF'] = demanda_individual
```

#### 4. Agregação por nó

```python
soma_por_fid = db.groupby('Input_FID')[['Consumo_Original', 'Consumo CANF', 'Consumo']].sum()
```

#### 5. Distribuição de perda física

**Método padrão (uniforme + pesos por consertos):**

```python
def ajustar_perdas_com_pesos(df, consertos, perda_total):
    # Nós com 0 consertos recebem 0 perda
    # Nós com consertos recebem proporcionalmente ao Join_Count normalizado
    df['peso'] = df['Join_Count'] / df['Join_Count'].sum()
    df['perda_ajustada'] = df['peso'] * perda_total
    return df
```

**Método por DMC (Paranoá-Itapoã):**

```python
# Cada zona DMC tem macro individual medido
perda_dmc = {
    'DMC1': 14.42,  # macro_dmc1 - micro_dmc1
    'DMC2': 25.70,
    'DMC3': 34.97,
    'DMC4': 30.75,
}
# Distribuído uniformemente entre nós de cada DMC
```

**Método por UDA com Thiessen (Gama):**

```python
macro_uda = {'GAM.002': 115.46, 'GAM.003': 71.10, 'GAM.004': 38.64}
# Para cada UDA: perda = (macro - micro) / n_ligações_UDA
```

**Método por classificação de OS (Vicente Pires):**

```python
constante_servico = {'cavalete': 1.54, 'ramal': 13.16, 'outros': 0.07}
# Peso de cada nó = soma das constantes de seus consertos
```

#### 6. Demanda final

```python
df['Demanda'] = df['Consumo'] + df['perda_ajustada']
Nos_final = pd.merge(df, Nos, on='NODENUM', how='right')
Nos_final['Demanda'] = Nos_final['Demanda'].fillna(0)
```

### Valores de Referência por Sistema

| Sistema | Macro (L/s) | CANF (L/s) | Método perda |
|---|---|---|---|
| Água Quente | 24.69 | 1.31 | consertos |
| Brazlândia | por UDA | — | por UDA |
| Gama | 225.20 total (3 UDAs) | — | Thiessen UDA |
| Paranoá-Itapoã | 105.84 total (4 DMCs) | — | por DMC |
| Recanto/RF2 | 472.04 | 17.43 | consertos |
| Vicente Pires | variável | — | classificação OS |

---

## 3. `Extrator.ipynb` — Extrator de Telemetria SCADA

**Propósito:** Converte relatórios HTML exportados do sistema SCADA da CAESB em Excel estruturado. Também converte planilhas de consertos em Shapefiles GIS.

### Entradas

```
Extrator de arquivos/Entrada/{sistema}/Pressão/*.html   ← relatórios de pressão
Extrator de arquivos/Entrada/{sistema}/Vazão/*.html     ← relatórios de vazão
Extrator de arquivos/Entrada/{sistema}/Conserto/*.xlsx  ← planilhas com lat/lon
```

**Formato HTML (padrão SCADA CAESB):**
- Encoding: `latin1`
- Tabela: `<table id="customers">`
- Pressão: 3 colunas (`Data/Hora`, `Pressão 1`, `Pressão 2`)
- Vazão: 2 colunas (`Data/Hora`, `Vazão`)

### Saídas

```
Extrator de arquivos/Saida/Pressão/{sistema}/*.xlsx
Extrator de arquivos/Saida/Vazão/{sistema}/*.xlsx
Extrator de arquivos/Saida/Camada/{sistema}/*.shp
```

### Lógica

```python
# Parse HTML
with open(path_html, 'r', encoding='latin1') as f:
    soup = BeautifulSoup(f.read(), 'html.parser')
table = soup.find('table', id='customers')

# Extrai dados
data = []
for row in table.find_all('tr')[1:]:      # pula cabeçalho
    cols = row.find_all('td')
    if len(cols) >= n_colunas:
        data.append([col.text.strip() for col in cols[:n_colunas]])

df = pd.DataFrame(data, columns=colunas)
df.to_excel(path_excel, index=False)

# Shapefile de consertos
geometry = [Point(xy) for xy in zip(df["LONGITUDE"], df["LATITUDE"])]
gdf = gpd.GeoDataFrame(df, geometry=geometry)
gdf.set_crs(epsg=4326, inplace=True)
gdf.to_file("*.shp")
```

> **Atenção:** ESRI Shapefile trunca nomes de colunas para 10 caracteres — `geopandas` emite `UserWarning` quando isso acontece.

---

## 4. `Atualizações.ipynb` — Atualização Incremental (RCE/RF2)

**Propósito:** Incorpora novas ligações e dados de consumo atualizados no modelo existente do Recanto das Emas / Riacho Fundo II.

### Entradas

| Arquivo | Registros | Descrição |
|---|---|---|
| `Inscrição Sem perda.xlsx` | 49.709 | base existente |
| `Ligacao_RCE_reborn.xlsx` | 1.577 | novas ligações |
| `Dados de volume consumido RCE e RF2.xlsx` | ~789.800 | faturamento recente |
| `Conserto_RCE_reborn.xlsx` | 1.405 | consertos atualizados |
| `Nos_RCE_atualização.xlsx` | 16.614 | tabela de nós atualizada |

### Saídas

`Atualização/Recanto Riacho 2/Nos atualizados RCE RF2.xlsx` (16.614 nós)

### Lógica

```python
# Empilha base + novas ligações
df_final = pd.concat([atual, ligacoes_novas_ajustado])   # 51.286 ligações

# Filtra faturamento 2026
fat_2026 = faturamento[faturamento['NR_AA_MM_RFRC_FECHAMENTO'].str[:4] == '2026']
Consumo = fat_2026.groupby('CO_INSCRICAO_IMOVEL')['VOLUME_CONSUMIDO_TOTAL'].mean()

# CANF: 17.43 L/s / 1.075 ligações CANF
demanda_canf = 17.43 / 1075

# Perda ponderada por consertos (mesma função de Demanda.ipynb)
```

**Verificação de consistência esperada:**
```
Soma Demanda: 471.96 L/s  ← vs macro 472.04 L/s
Discrepância: 5 NODENUMs não encontrados ['13543','13544','16517','7252','7616']
```

---

## 5. `Criando simulação.ipynb` — Gerador de Arquivo EPANET (.inp)

**Propósito:** Monta o arquivo `.inp` do EPANET conectando tubulações a nós via junção espacial por coordenadas.

### Entradas

| Arquivo | Localização | Colunas chave |
|---|---|---|
| `*.xlsx` | `Rede tratada/{sistema}/` | `X_INI`, `Y_INI`, `X_FIM`, `Y_FIM`, `rugosidade final`, `diameter`, `Shape__Len` |
| `*.xlsx` | `Demanda tratada/{sistema}/` | `NODENUM`, `COTA`, `CONS_LPS`, `X_COORD`, `Y_COORD` |

### Saídas

`Criando arquivo EPANET/Epanet/{sistema}/*.inp`

### Etapa Crítica: Junção Espacial

```python
# Arredonda coordenadas para 4 casas decimais (tolerância de match)
Rede["X_INI"] = Rede["X_INI"].round(4)
Nos["X_COORD"] = Nos["X_COORD"].round(4)

# Match nó inicial
rede_ini = pd.merge(
    Rede, Nos,
    left_on=['X_INI', 'Y_INI'],
    right_on=['X_COORD', 'Y_COORD'],
    how='left'
).rename(columns={'NODENUM': 'NODENUM_INICIAL'})

# Match nó final
rede_completa = pd.merge(
    rede_ini, Nos,
    left_on=['X_FIM', 'Y_FIM'],
    right_on=['X_COORD', 'Y_COORD'],
    how='left'
).rename(columns={'NODENUM': 'NODENUM_FINAL'})
```

> **Atenção:** `NODENUM = NaN` após merge significa que a coordenada da extremidade da tubulação não coincide com nenhum nó. Tubulações com `NaN` em `NODENUM_INICIAL` ou `NODENUM_FINAL` devem ser investigadas antes de importar no EPANET.

### Escrita do `.inp`

```python
with open(caminho_inp, 'w') as f:
    f.write("[TITLE]\n\n")

    f.write("[JUNCTIONS]\n;ID Elev Demand\n")
    for _, row in Nos.iterrows():
        f.write(f" {int(row['NODENUM'])} {row['COTA']:.2f} {row['CONS_LPS']:.4f} ;\n")

    f.write("\n[PIPES]\n;ID Node1 Node2 Length Diameter Roughness\n")
    for _, row in rede_completa.iterrows():
        f.write(f" {int(row['ID'])} {int(row['NODENUM_INICIAL'])} {int(row['NODENUM_FINAL'])} "
                f"{row['Shape__Len']:.2f} {row['diameter']:.0f} {row['rugosidade final']:.0f}\n")

    f.write("\n[COORDINATES]\n;Node X Y\n")
    for _, row in Nos.iterrows():
        f.write(f" {int(row['NODENUM'])} {row['X_COORD']:.4f} {row['Y_COORD']:.4f}\n")

    f.write("\n[OPTIONS]\n")
    f.write("Units               LPS\n")
    f.write("Headloss            H-W\n")
    f.write("Duration            24.000000 Hours\n")
    f.write("Hydraulic Timestep  1.000000 Hours\n")
    f.write("Pattern Timestep    1.000000 Hours\n")
```

---

## 6. `Calibração.ipynb` — Arquivos de Calibração de Campo

**Propósito:** Processa séries temporais de pressão e vazão medidas em campo, remove outliers e gera arquivos de calibração no formato EPANET.

### Entradas

`Extrator de arquivos/Saida/{Pressão|Vazão}/{sistema}/*.xlsx` — até 35 instrumentos (`df1`…`df35`)

### Saídas

```
Calibração/{sistema}/Calibração Pressão *.txt    ← padrão EPANET
Calibração/{sistema}/Calibração Vazão *.txt
Calibração/{sistema}/Calibração Pressão *.dat    ← Samambaia usa extensão .dat
Calibração/{sistema}/Montante VRPs.xlsx          ← análise VRP montante/jusante
```

### Pipeline de Tratamento

```python
# 1. Remoção de zeros
df = df[df['MED'] != 0]

# 2. Outliers — Passe 1 (IQR)
Q1, Q3 = df['MED'].quantile([0.25, 0.75])
IQR = Q3 - Q1
df = df[(df['MED'] >= Q1 - 1.5*IQR) & (df['MED'] <= Q3 + 1.5*IQR)]

# 3. Outliers — Passe 2 (σ)
media, std = df['MED'].mean(), df['MED'].std()
df = df[(df['MED'] >= media - 3*std) & (df['MED'] <= media + 3*std)]

# 4. Média por hora cheia
df['Hora'] = df['Data/Hora'].dt.strftime('%H:%M')
df = df[df['Hora'].str.endswith(':00')]
media_horaria = df.groupby(['Nome', 'Hora'])['MED'].mean()
```

### Escrita do Arquivo de Calibração

```python
primeiro = True
with open(caminho_txt, 'w') as f:
    for (nome, hora), valor in media_horaria.items():
        if primeiro:
            f.write(f"{nome} {hora} {valor:.2f}\n")
            primeiro = False
        else:
            # Continua mesmo instrumento: espaços de alinhamento
            f.write(f"{'':>len(nome)} {hora}  {valor:.2f}\n")
```

**Formato de saída:**
```
PM.VRP.BRZ.001 00:00 37.40
               01:00  39.11
               ...
               23:00  36.87

PM.VRP.BRZ.002 00:00 45.12
```

---

## 7. `Padrão de consumo e vazão.ipynb` — Padrões `.pat` de Demanda

**Propósito:** Cria padrões de consumo horário normalizados para uso no EPANET. Inclui calibração iterativa por minimização de erro de pressão.

### Entradas

`Extrator de arquivos/Saida/Vazão/{sistema}/*.xlsx` — até 9 instrumentos (`df1`…`df9`)

### Saídas

```
Padrão de consumo/{sistema}/Padrão {instrumento}.pat
Padrão de consumo/{sistema}/{instrumento}.txt
```

### Normalização do Padrão

```python
# Média horária
media_horaria = df.groupby('Hora')['MED'].mean()

# Padrão normalizado: Q_hora / Q_média
padrao = media_horaria / media_horaria.mean()
# Soma dos fatores = 24.0 (uma por hora)
```

### Calibração por Minimização (scipy)

```python
from scipy.optimize import minimize

def objetivo(padrao_vetor):
    # Simula EPANET com novo padrão (via arquivo .inp modificado)
    pressao_simulada = simular_epanet(padrao_vetor)
    return np.sum((pressao_simulada - pressao_observada) ** 2)

resultado = minimize(objetivo, padrao_inicial, method='Nelder-Mead')
padrao_calibrado = resultado.x
```

Pós-ajuste: suavização com `scipy.ndimage.uniform_filter1d` + normalização para soma = 24.

### Escrita do `.pat`

```python
with open(caminho_pat, 'w') as f:
    f.write("EPANET Pattern Data\n")
    f.write(f"{nome_instrumento}\n")
    for valor in padrao:
        f.write(f"{valor:.2f}\n")   # 24 linhas
```

---

## 8. `Padrão VRPs e Nivel.ipynb` — Padrões de Nível e VRP

**Propósito:** Gera padrões de nível de reservatório (`.pat`) e padrões de pressão de VRPs (`.txt`) para representar boundary conditions no EPANET.

### Entradas

Dados de nível de câmaras de reservatório e pressão de VRPs (Excel/CSV, via Extrator).

### Saídas

```
Padrão VRPs_Nivel/{sistema}/*.txt     ← pressão VRP (mesmo formato de Calibração)
Padrão VRPs_Nivel/{sistema}/*.pat     ← nível de reservatório normalizado
Padrão VRPs_Nivel/{sistema}/Media*.xlsx
```

### Cálculo do Padrão de Nível

```python
# Parâmetros do reservatório (exemplo RAP.RCE.001)
Cota_extravazor = 1266.5   # cota da borda (m)
Nivel_max = 5              # altura máxima da câmara (m)
Cota_solo = Cota_extravazor - Nivel_max   # = 1261.5 m (fundo)

# Cota real = fundo + nível medido
df['Cota_reservatorio'] = Cota_solo + df['MED']

# Padrão normalizado (valores ≈ 1.001 a 1.004)
df['Padrao'] = df['Cota_reservatorio'] / Cota_solo
```

### Análise Dia/Noite

```python
dia = df[(df['Hora'] >= 6) & (df['Hora'] < 22)]
noite = df[(df['Hora'] >= 23) | (df['Hora'] < 6)]

print(f"Média dia:   {dia['MED'].mean():.2f} m")
print(f"Média noite: {noite['MED'].mean():.2f} m")
```

---

## 9. `Cavitação.ipynb` — Análise de Cavitação em VRPs

**Propósito:** Calcula risco de cavitação em VRPs para múltiplos cenários de operação e gera gráficos e tabelas de dimensionamento.

### Entradas

| Arquivo | Descrição |
|---|---|
| `Extrator de arquivos/Saida/Vazão/{sistema}/*.xlsx` | séries de vazão por VRP |
| `Repositório/{sistema}/PLANILHA PARA ESTUDO DE PERDA DE CARGA.xlsx` | pressões simuladas EPANET |
| `Cavitação/Tabela cavitação.xlsx` | Cv crítico por diâmetro e modelo de válvula |
| `Cavitação/{sistema}/Entrada/Cav *.xlsx` | dados por cenário (abas = VRPs) |

### Saídas

```
Cavitação/{sistema}/Graficos/*.png
Cavitação/{sistema}/Saida/*.xlsx
Cavitação/{sistema}/Tabela/Resultado*.xlsx
Cavitação/{sistema}/*.pdf
```

### Equações

**Velocidade no tubo:**
```python
Q_m3s = MED_lps / 1000
A = np.pi * (D_mm / 1000 / 2) ** 2
V = Q_m3s / A   # m/s
```

**Coeficiente de vazão Cv:**
```python
Q_m3h = Q_lps * 3.6
delta_p_kgf = (P_mont_mca - P_jus_mca) * 0.0980665   # mca → kgf/cm²
Cv = Q_m3h / np.sqrt(delta_p_kgf)
```

**Critério:** se `Cv_calculado > Cv_critico_tabelado` → risco de cavitação.

### Automação por Cenário

```python
xls = pd.ExcelFile('Cav Cenario 1.xlsx')
for aba in xls.sheet_names:
    # Cada aba = uma VRP
    df_vrp = pd.read_excel(xls, sheet_name=aba)
    # Calcula Cv para cada hora
    # Compara com tabela crítica
    # Gera gráfico comparativo 3h vs 12h
    plt.savefig(f"Graficos/{aba}.png")
```

**PDF de resultados** via `reportlab`:
```python
from reportlab.platypus import SimpleDocTemplate, Table
doc = SimpleDocTemplate("Resultado.pdf")
doc.build([Table(dados, style=estilo)])
```
