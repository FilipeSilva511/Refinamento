# Refinamento de Modelos Hidráulicos EPANET — CAESB/DF

Pipeline completo de scripts Python/Jupyter para refinamento de modelos hidráulicos de abastecimento de água operados pela **CAESB** no Distrito Federal. Transforma dados brutos de GIS, faturamento e telemetria de campo em arquivos de entrada para o simulador **EPANET**.

---

## Sistemas Cobertos

| Sigla | Sistema | Status |
|---|---|---|
| AGQ / AGC | Água Quente | Calibração produzida |
| BRZ | Brazlândia | Calibração + padrões produzidos |
| GAM | Gama | Calibração + padrões produzidos |
| PRN / ITP | Paranoá-Itapoã | Modelo completo + 4 DMCs |
| RCE / RF2 | Recanto das Emas / Riacho Fundo II | Modelo + atualização reborn |
| SAM | Samambaia | 8 padrões `.pat` produzidos |
| SBS | São Sebastião | Em desenvolvimento |
| VCP | Vicente Pires | Modelo completo `.inp` com demanda |

---

## Pipeline

```
┌──────────────────────────────────────────────────────────────────┐
│                        FONTES DE DADOS                           │
├─────────────────┬──────────────────────┬─────────────────────────┤
│  GIS (Excel)    │  Faturamento (Excel) │  Telemetria SCADA (HTML)│
└────────┬────────┴──────────┬───────────┴──────────────┬──────────┘
         │                   │                           │
         ▼                   ▼                           ▼
    Rede.ipynb          Demanda.ipynb              Extrator.ipynb
         │                   │                           │
         ▼                   ▼              ┌────────────┼────────────┐
  Rede tratada/       Demanda tratada/      │            │            │
  *.xlsx              *.xlsx               ▼            ▼            ▼
         │                   │         Calibração  Padrão       Padrão
         │            Atualizações      .ipynb     consumo      VRPs e
         │            .ipynb                       .ipynb       Nivel.ipynb
         └──────────┬─────────┘             │            │            │
                    │                       ▼            ▼            ▼
                    ▼                   .txt/.dat     .pat         .txt/.pat
           Criando simulação.ipynb
                    │                           │
                    ▼                           ▼
              *.inp (EPANET)             Cavitação.ipynb → PNG/PDF
```

### Ordem de execução obrigatória

```
1. Extrator.ipynb          → converte HTML SCADA → Excel
2. Rede.ipynb              → rede GIS + rugosidades H-W
3. Demanda.ipynb           → alocação de consumo nos nós
4. Atualizações.ipynb      → [opcional] incorpora dados reborn
5. Criando simulação.ipynb → gera .inp EPANET
6. Calibração.ipynb        → arquivos .txt/.dat de calibração
7. Padrão consumo e vazão.ipynb → padrões .pat de demanda
8. Padrão VRPs e Nivel.ipynb   → padrões de nível e VRP
9. Cavitação.ipynb         → [opcional] análise de cavitação
```

---

## Estrutura de Diretórios

```
Refinamento/
├── Rede.ipynb                            # trata rede GIS → rugosidades
├── Demanda.ipynb                         # aloca consumo e perdas nos nós
├── Extrator.ipynb                        # HTML SCADA → Excel/Shapefile
├── Atualizações.ipynb                    # atualização incremental RCE/RF2
├── Criando simulação.ipynb               # gera .inp EPANET
├── Calibração.ipynb                      # dados de campo → .txt calibração
├── Padrão de consumo e vazão.ipynb       # séries de vazão → .pat
├── Padrão VRPs e Nivel.ipynb             # nível reservatório + VRP → .pat/.txt
├── Cavitação.ipynb                       # análise Cv e cavitação de VRPs
│
├── Rede bruta/          ← exportações GIS (entrada)
├── Rede tratada/        ← saída do Rede.ipynb
├── Demanda bruta/       ← cadastro de ligações + faturamento (entrada)
├── Demanda tratada/     ← saída do Demanda.ipynb
├── Atualização/         ← novas ligações para incorporação
│
├── Extrator de arquivos/
│   ├── Entrada/         ← HTMLs brutos por sistema
│   └── Saida/           ← Excel extraídos + shapefiles
│
├── Calibração/          ← .txt/.dat por sistema
├── Padrão de consumo/   ← .pat de demanda por instrumento
├── Padrão VRPs_Nivel/   ← .pat/.txt de nível e VRP
├── Cavitação/           ← gráficos PNG + tabelas PDF
│
├── Criando arquivo EPANET/
│   └── Epanet/          ← .inp finais por sistema
│
├── Tabela Rugosidade x Idade - FF.xlsx   # H-W por idade/diâmetro (Azevedo Neto)
├── Diametro interno.xlsx                 # DN → DI por material
└── Diametro e Materias comerciais.xlsx   # diâmetros comerciais válidos
```

---

## Instalação

### Pré-requisitos

- Python 3.9+
- Jupyter Notebook ou JupyterLab
- Anaconda recomendado (simplifica instalação de geopandas/shapely)

### Dependências

```bash
pip install pandas numpy matplotlib plotly seaborn
pip install geopandas shapely pyproj folium
pip install beautifulsoup4 lxml
pip install scipy pillow tqdm
pip install reportlab openpyxl xlrd
```

Com Anaconda (recomendado para evitar conflitos de compilação):
```bash
conda install geopandas shapely pyproj
pip install folium reportlab beautifulsoup4 plotly tqdm
```

### Verificação rápida

```python
import pandas as pd, numpy as np, geopandas as gpd
from bs4 import BeautifulSoup
from scipy.optimize import minimize
import reportlab
print("OK")
```

---

## Como Usar

### Para um sistema completo (exemplo: Brazlândia)

**1. Preparar dados brutos**
```
Rede bruta/Brazlândia/          ← exportação GIS da rede
Demanda bruta/Brazlândia/       ← Ligacoes_BRZ.xlsx + Volume Consumido BRZ.xlsx
Extrator de arquivos/Entrada/   ← HTMLs de pressão e vazão dos instrumentos
```

**2. Executar notebooks em ordem**

Abrir cada notebook, ajustar o caminho do sistema no início da célula e executar:

```python
# Exemplo: ajuste de caminho em Rede.ipynb
sistema = 'Brazlândia'
arquivo_rede = f'Rede bruta\\{sistema}\\Rede_BRZ.xlsx'
```

**3. Coletar outputs**
```
Rede tratada/Brazlândia/*.xlsx
Demanda tratada/Brazlândia/*.xlsx
Criando arquivo EPANET/Epanet/Brazlândia/*.inp
Calibração/Brazlândia/*.txt
Padrão de consumo/Brazlândia/*.pat
```

**4. Importar no EPANET**
- Abrir `.inp` no EPANET 2.2
- Importar padrões `.pat` via `Project > Patterns`
- Importar calibração `.txt` via `Project > Calibration Data`

---

## Formatos de Arquivo

### `.inp` — Modelo EPANET

```
[JUNCTIONS]
;ID        Elev    Demand
 0         1113.61  0.11   ;
 3         1111.55  0.68   ;

[PIPES]
;ID  Node1  Node2  Length  Diameter  Roughness
 0   1073   1094   1.22    50        130

[COORDINATES]
;Node   X              Y
 0      176550.9344    8233894.0

[OPTIONS]
Units               LPS
Headloss            H-W
Duration            24 Hours
Hydraulic Timestep  1 Hours
```

### `.pat` — Padrão de Consumo EPANET

```
EPANET Pattern Data
VZ1.DMC.SAM.005
0.69
0.43
0.28
...      ← 24 valores (Q_hora / Q_média)
0.88
```

### `.txt` — Calibração de Pressão/Vazão

```
PM.VRP.BRZ.001 00:00 37.40
               01:00  39.11
               02:00  39.99
               ...
               23:00  36.87

PM.VRP.BRZ.002 00:00 45.12
               ...
```

---

## Modelo Técnico

### Hazen-Williams (rugosidade de tubulações)

Coeficiente C varia por material:

| Material | C calculado |
|---|---|
| Ferro Fundido (FF) | Lookup por idade × diâmetro (Azevedo Neto) |
| PVC | ~132.5 (valor do GIS) |
| PEAD | ~140.0 (valor do GIS) |
| PVC DEFOFO | ~132.5 (valor do GIS) |

Discretização para lookup:
- Diâmetro: arredonda para múltiplo de 50mm (mínimo 100)
- Idade: arredonda para múltiplo de 5 anos

### Alocação de Demanda

```
Demanda_nó = Consumo_faturado_alocado + CANF_uniforme + Perda_ponderada
```

- **Consumo faturado**: média mensal de m³/ligação convertida para L/s
- **CANF**: total fixo por sistema dividido entre ligações sem situação definida
- **Perda física**: diferença macro − micro distribuída por peso de consertos por nó

### Metodologias por sistema

| Sistema | Perda | Padrão |
|---|---|---|
| Água Quente | uniforme + consertos | único |
| Brazlândia | por UDA | por UDA |
| Gama | por UDA (Thiessen) | por UDA |
| Paranoá-Itapoã | por DMC | por DMC (4 zonas) |
| Recanto/RF2 | uniforme + consertos | único |
| Vicente Pires | por OS (cavalete/ramal/outros) | único |

### Cavitação em VRPs

```
Cv = Q [m³/h] / √(ΔP [kgf/cm²])
   onde ΔP [kgf/cm²] = ΔP [mca] × 0.0980665
```

Comparado com Cv crítico tabelado por diâmetro nominal da válvula.

---

## Nomenclatura de Instrumentos (CAESB)

```
{TIPO}.{SISTEMA}.{NUMERO}
```

| Prefixo | Instrumento |
|---|---|
| `VRP` | Válvula Redutora de Pressão |
| `VZ1` | Macrômetro (vazão) |
| `PM1/PM2/PM3` | Ponto de medição de pressão |
| `DMC` | Distrito de Medição e Controle |
| `UDA` | Unidade de Distribuição de Água |
| `RAP` | Reservatório de Apoio |
| `REL` | Reservatório Elevado |
| `ERE` | Estação de Recalque |
| `EBO` | Estação Booster |
| `AAT` | Adutora de Água Tratada |

Exemplos: `VZ1.DMC.SAM.005`, `PM1.UDA.BRZ.001`, `VRP.VCP.013`

---

## Sistemas de Coordenadas

| CRS | EPSG | Onde é usado |
|---|---|---|
| SIRGAS 2000 / UTM 23S | 31983 | Coordenadas X/Y nos dados GIS |
| SIRGAS 2000 geográfico | 4674 | Visualização e shapefiles |
| WGS84 | 4326 | Shapefiles de consertos |

---

## Limitações Conhecidas

- **Caminhos Windows hardcoded** — todos os notebooks usam `\\`; em Linux/Mac substituir por `/` ou usar `pathlib.Path`
- **Merge espacial por float** — tubulações conectam a nós por coordenadas com 4 casas decimais; discrepâncias GIS quebram join silenciosamente
- **Valores macro hardcoded** — L/s totais por sistema devem ser atualizados manualmente a cada ciclo
- **CANF hardcoded** — 17.43 L/s para RCE/RF2, 1.31 L/s para AGQ
- **Sem balanço hídrico automático** — verificar `sum(Demanda) ≈ Macro` manualmente após processamento
- **FutureWarning pandas 3.0** — `.fillna(inplace=True)` deprecado; funciona mas quebrará no pandas 3.0

---

## Documentação Adicional

| Arquivo | Conteúdo |
|---|---|
| [`CLAUDE.md`](CLAUDE.md) | Documentação técnica completa para todos os notebooks |
| [`docs/notebooks.md`](docs/notebooks.md) | Referência detalhada de cada notebook (entradas, saídas, equações) |
| [`docs/formatos.md`](docs/formatos.md) | Especificação completa dos formatos de arquivo |
| [`docs/sistemas.md`](docs/sistemas.md) | Status e inventário de dados por sistema |
| [`docs/configuracao.md`](docs/configuracao.md) | Configuração de ambiente e troubleshooting |

---

## Licença

Ver [`LICENSE`](LICENSE).
