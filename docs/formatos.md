# Formatos de Arquivo

Especificação completa de todos os formatos produzidos e consumidos pelo pipeline.

---

## Arquivos de Entrada

### Excel GIS — Rede Bruta

Exportação direta do GIS da CAESB. Colunas utilizadas pelo `Rede.ipynb`:

```
codunidade   | str   | identificador da unidade hidráulica
material     | str   | 'FF', 'PVC', 'PEAD', 'PVC DEFOFO'
diameter     | float | DN em mm
Shape__Len   | float | comprimento em metros
rugosidade   | float | C Hazen-Williams (GIS)
dataimplan   | date  | data de implantação
creationda   | date  | data de criação no GIS
X_INI        | float | UTM 23S, nó inicial (m)
Y_INI        | float | UTM 23S, nó inicial (m)
X_FIM        | float | UTM 23S, nó final (m)
Y_FIM        | float | UTM 23S, nó final (m)
```

### Excel Ligações — Demanda Bruta

```
INSCRICAO_   | int   | número de inscrição do imóvel
Input_FID    | int   | NODENUM do nó mais próximo
RADESC       | str   | Região Administrativa
SITUACAO_1   | str   | situação da ligação (vazio = CANF)
TIPOAGRUPA   | str   | 'Agrupada' é removida do processamento
POINT_X      | float | coordenada WGS84 (lon)
POINT_Y      | float | coordenada WGS84 (lat)
```

### Excel Faturamento — Volume Consumido

```
CO_INSCRICAO_IMOVEL        | int   | número de inscrição
VOLUME_CONSUMIDO_TOTAL     | float | m³/mês
NR_AA_MM_RFRC_FECHAMENTO   | str   | período de referência 'AAAAMM'
```

### Excel Consertos — Ordens de Serviço

```
Input_FID  | int | NODENUM do nó de reparo
Join_Count | int | número de reparos neste nó
```

Quando em shapefile (para conversão via Extrator):
```
LATITUDE   | float | WGS84
LONGITUDE  | float | WGS84
RA         | str   | Região Administrativa
OS         | str   | número da OS
```

### Excel Nós

```
NODENUM    | int/str | identificador do nó EPANET
ELEVATION  | float   | cota em metros
Sistema    | str     | código do sistema (ex: 'RCE')
Localidade | str     | nome da localidade
RAP        | str     | RAP associado
UDA        | str     | código da UDA (ex: 'UDA.GAM.002')
DMC        | str     | código do DMC (ex: 'DMC.PRN.001')
VRP        | str     | VRP associada
X_COORD    | float   | UTM 23S (m)
Y_COORD    | float   | UTM 23S (m)
```

### HTML SCADA

Relatórios exportados do sistema de telemetria CAESB:

```html
<table id="customers">
  <tr>
    <th>Data/Hora</th>
    <th>Pressão 1</th>    <!-- ou Vazão -->
    <th>Pressão 2</th>    <!-- só em pressão -->
  </tr>
  <tr>
    <td>01/04/2026 00:00</td>
    <td>45.23</td>
    <td>38.71</td>
  </tr>
  ...
</table>
```

- Encoding: `latin1`
- Um arquivo HTML por instrumento
- Nome do arquivo = nome do instrumento (ex: `VRP.VCP.013.html`)

---

## Arquivos de Saída

### `.inp` — Modelo EPANET

Formato texto com seções delimitadas por `[NOME]`. Gerado por `Criando simulação.ipynb`.

```
[TITLE]

[JUNCTIONS]
;ID        Elev      Demand
 0         1113.61   0.1109   ;
 3         1111.55   0.6758   ;
 7         1109.23   0.0000   ;

[PIPES]
;ID   Node1  Node2   Length    Diameter  Roughness  MinorLoss  Status
 0    1073   1094    1.22      50        130        0          Open
 1    1094   1046    2.17      50        130        0          Open

[COORDINATES]
;Node   X              Y
 0      176550.9344    8233894.0000
 3      176573.2100    8233901.5500

[OPTIONS]
Units               LPS
Headloss            H-W
Duration            24.000000 Hours
Hydraulic Timestep  1.000000 Hours
Pattern Timestep    1.000000 Hours
Report Timestep     1.000000 Hours
Start ClockTime     12 am
Statistic           None

[TIMES]
Duration            24.000000 Hours
Hydraulic Timestep  1.000000 Hours
Pattern Timestep    1.000000 Hours
Pattern Start       0.000000 Hours
Report Timestep     1.000000 Hours
Report Start        0.000000 Hours
Start ClockTime     12 am
Statistic           None

[REPORT]
Status              No
Summary             No
Page                0

[END]
```

**Unidades:** LPS (litros por segundo)  
**Fórmula de perda de carga:** Hazen-Williams  
**Duração:** 24 horas  
**Timestep:** 1 hora  

Sistemas com padrão de demanda terão coluna `Pattern` no `[JUNCTIONS]`:
```
[JUNCTIONS]
;ID   Elev    Demand   Pattern
 0    1113.61  0.1109  Consumo
```

### `.pat` — Padrão de Demanda EPANET

Arquivo texto com 24 fatores de multiplicação horária. Gerado por `Padrão de consumo e vazão.ipynb` e `Padrão VRPs e Nivel.ipynb`.

```
EPANET Pattern Data
VZ1.DMC.SAM.005
0.69
0.43
0.28
0.22
0.22
0.28
0.48
0.78
0.88
1.11
1.34
1.53
1.73
1.57
1.49
1.25
1.22
1.26
1.26
1.41
1.34
1.27
1.11
0.88
```

- Linha 1: `EPANET Pattern Data` (literal)
- Linha 2: nome do instrumento/padrão
- Linhas 3–26: 24 fatores (hora 0h a 23h), um por linha
- Fator = Q_hora / Q_média
- Soma dos fatores ≈ 24.0

**Padrão de nível de reservatório** (valores próximos de 1.0):
```
EPANET Pattern Data
Padrão de Nivel RAP.RCE.001
1.001982
1.002235
1.002748
...
```
- Fator = Cota_hora / Cota_base
- Cota_base = elevação do fundo do reservatório
- Cota_hora = fundo + nível medido naquela hora

### `.txt` — Calibração EPANET

Formato texto para calibração de pressão e vazão. Gerado por `Calibração.ipynb` e `Padrão VRPs e Nivel.ipynb`.

```
PM.VRP.BRZ.001 00:00 37.40
               01:00  39.11
               02:00  39.99
               03:00  40.54
               04:00  40.78
               05:00  40.89
               06:00  37.41
               07:00  34.17
               08:00  33.12
               09:00  33.21
               10:00  33.57
               11:00  34.08
               12:00  34.63
               13:00  33.76
               14:00  34.09
               15:00  33.89
               16:00  34.17
               17:00  33.74
               18:00  32.93
               19:00  32.87
               20:00  33.83
               21:00  35.07
               22:00  36.10
               23:00  36.87

PM.VRP.BRZ.002 00:00 45.12
               01:00  46.33
               ...
```

**Regras de formatação:**
- Primeira linha de cada instrumento: `{NOME} {HH:MM} {valor}`
- Linhas subsequentes do mesmo instrumento: espaços à esquerda alinhando `HH:MM` com a primeira
- Linha em branco entre instrumentos
- Valores em mca (metros de coluna d'água) para pressão, L/s para vazão
- Horas cheias apenas (00:00, 01:00, ..., 23:00)

### `.dat` — Calibração Samambaia

Mesmo conteúdo e formato do `.txt`, apenas extensão diferente. Usado por convenção interna da CAESB para o sistema Samambaia.

---

## Tabelas de Referência

### `Tabela Rugosidade x Idade - FF.xlsx`

Tabela Hazen-Williams para Ferro Fundido (Azevedo Neto, Manual de Hidráulica):

```
         | DN 100 | DN 150 | DN 200 | DN 250 | DN 300 | ...
Idade 0  |  135   |  138   |  140   |  141   |  142   |
Idade 5  |  130   |  133   |  135   |  136   |  137   |
Idade 10 |  125   |  128   |  130   |  131   |  132   |
...
```

- Linhas = idade em anos (0, 5, 10, 15, ...)
- Colunas = diâmetro nominal em mm (100, 150, 200, ...)
- Valores = coeficiente C de Hazen-Williams

### `Diametro interno.xlsx`

Mapeamento DN → DI por material:

```
Material    | DN  | DI
FF          | 100 | 98.0
FF          | 150 | 148.0
PVC         | 100 | 102.0
PEAD        | 100 | 88.0
PVC DEFOFO  | 100 | 97.0
```

### `Diametro e Materias comerciais.xlsx`

Combinações material × DN comercialmente válidas — usado para anti-join de validação em `Rede.ipynb`.

### `Cavitação/Tabela cavitação.xlsx`

Cv crítico por diâmetro nominal de válvula e modelo:

```
DN  | Cv_critico
 50 | 12.5
 80 | 28.0
100 | 55.0
150 | 120.0
200 | 210.0
```

---

## Shapefiles

Gerados por `Extrator.ipynb` a partir de planilhas de consertos:

```
*.shp   — geometrias Point (WGS84, EPSG:4326)
*.dbf   — atributos: LATITUDE, LONGITUDE, RA, OS, Categoria
*.prj   — definição do CRS
*.shx   — índice espacial
```

> Atenção: ESRI Shapefile trunca nomes de campo para 10 caracteres. `Categoria de serivço` → `Categoria`.
