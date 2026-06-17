# Configuração de Ambiente

Guia completo de instalação, dependências e troubleshooting para execução dos notebooks.

---

## Requisitos do Sistema

- Python 3.9 ou superior
- Jupyter Notebook ≥ 6.x ou JupyterLab ≥ 3.x
- Windows 10/11 (caminhos dos notebooks usam `\\`)
- ~2 GB de espaço em disco para dados e outputs

> **Linux/Mac:** todos os caminhos nos notebooks estão hardcoded com `\\`. Substituir por `/` ou usar `pathlib.Path` antes de executar.

---

## Instalação

### Opção 1 — Anaconda (recomendado)

Evita conflitos de compilação de bibliotecas geoespaciais:

```bash
# Criar ambiente isolado
conda create -n refinamento python=3.11
conda activate refinamento

# Bibliotecas geoespaciais via conda (compiladas)
conda install geopandas shapely pyproj fiona

# Restante via pip
pip install folium reportlab beautifulsoup4 plotly tqdm
pip install pandas numpy matplotlib seaborn scipy pillow openpyxl xlrd lxml
```

### Opção 2 — pip puro

```bash
python -m venv .venv
.venv\Scripts\activate          # Windows
source .venv/bin/activate       # Linux/Mac

pip install -r requirements.txt
```

### `requirements.txt` (gerado para referência)

```
pandas>=1.5.0
numpy>=1.23.0
matplotlib>=3.6.0
plotly>=5.10.0
seaborn>=0.12.0
geopandas>=0.12.0
shapely>=1.8.0
pyproj>=3.4.0
folium>=0.14.0
beautifulsoup4>=4.11.0
lxml>=4.9.0
scipy>=1.9.0
Pillow>=9.0.0
tqdm>=4.64.0
reportlab>=3.6.0
openpyxl>=3.0.0
xlrd>=2.0.0
```

### Verificação da instalação

```python
import pandas as pd
import numpy as np
import geopandas as gpd
from bs4 import BeautifulSoup
from scipy.optimize import minimize
from scipy.ndimage import uniform_filter1d
import reportlab
import folium
import plotly
print("Todas as bibliotecas importadas com sucesso.")
```

---

## Configuração dos Notebooks

### Diretório de trabalho

Todos os notebooks devem ser abertos com o **diretório de trabalho** sendo a raiz do repositório (`Refinamento/`). Os caminhos nos notebooks são relativos a essa raiz:

```python
# Exemplo em Rede.ipynb
pd.read_excel('Rede bruta\\Brazlândia\\Rede_BRZ.xlsx')
# Caminho relativo à raiz do projeto
```

Para iniciar Jupyter na raiz correta:
```bash
cd C:\caminho\para\Refinamento
jupyter notebook
```

### Ajuste de sistema por notebook

Cada notebook contém uma célula no início com caminhos configuráveis. Ajustar antes de executar:

**`Rede.ipynb`:**
```python
sistema = 'Brazlândia'
arquivo_rede = f'Rede bruta\\{sistema}\\Rede_BRZ.xlsx'
arquivo_saida = f'Rede tratada\\{sistema}\\Rede_BRZ_tratada.xlsx'
```

**`Demanda.ipynb`:**
```python
# Cada sistema tem um bloco separado de células
# Localizar o bloco do sistema desejado e executar apenas ele
sistema = 'Brazlândia'
arquivo_ligacoes = f'Demanda bruta\\{sistema}\\Ligacoes_BRZ.xlsx'
arquivo_faturamento = f'Demanda bruta\\{sistema}\\Dados de Volume Consumido BRZ.xlsx'
```

**`Calibração.ipynb`:**
```python
# Configurar datas de início e fim
data_inicio = pd.Timestamp('2026-04-01')
data_fim = pd.Timestamp('2026-04-08')
```

---

## Problemas Comuns

### `FileNotFoundError` ao ler Excel

**Causa:** notebook executado de diretório diferente da raiz, ou caminho com `\\` em Linux/Mac.

**Solução:**
```python
# Opção 1: verificar diretório atual
import os
print(os.getcwd())   # deve terminar em 'Refinamento'

# Opção 2: usar pathlib (cross-platform)
from pathlib import Path
arquivo = Path('Rede bruta') / 'Brazlândia' / 'Rede_BRZ.xlsx'
df = pd.read_excel(arquivo)
```

### `KeyError: 'NODENUM'` após merge

**Causa:** merge retornou coluna como `NODENUM_x` e `NODENUM_y` por conflito de nome.

**Solução:**
```python
# Antes do merge, renomear coluna conflitante
Nos = Nos.rename(columns={'NODENUM': 'NODENUM'})
# Após merge, verificar colunas
print(df.columns.tolist())
# Usar sufixos explícitos
df = pd.merge(a, b, on='NODENUM', suffixes=('', '_nos'))
```

### `NaN` em `NODENUM_INICIAL` ou `NODENUM_FINAL` (Criando simulação)

**Causa:** coordenada da extremidade da tubulação não coincide com nenhum nó (discrepância de precisão GIS).

**Diagnóstico:**
```python
# Verificar tubulações sem match
sem_ini = rede_completa[rede_completa['NODENUM_INICIAL'].isna()]
sem_fim = rede_completa[rede_completa['NODENUM_FINAL'].isna()]
print(f"Sem nó inicial: {len(sem_ini)}")
print(f"Sem nó final:   {len(sem_fim)}")

# Verificar coordenadas problemáticas
print(sem_ini[['X_INI', 'Y_INI']].head())
```

**Solução:** exportar as coordenadas problemáticas para o GIS e corrigir o snap nó-tubulação.

### `FutureWarning: DataFrame.fillna with 'method' is deprecated`

**Causa:** pandas ≥ 2.0 deprecou `.fillna(method='ffill')`. Funciona mas gerará erro no pandas 3.0.

**Solução:**
```python
# Antes (deprecado)
df['col'].fillna(method='ffill', inplace=True)

# Depois (pandas 2.0+)
df['col'] = df['col'].ffill()
```

### `FutureWarning: include_groups`

**Causa:** `groupby().apply()` incluirá a coluna de grupo no DataFrame passado à função, deprecated.

**Solução:**
```python
# Antes
df.groupby('col').apply(func)

# Depois
df.groupby('col').apply(func, include_groups=False)
```

### `ValueError: Table found but no data` (Extrator)

**Causa:** HTML exportado com encoding diferente de `latin1`, ou estrutura da tabela alterada.

**Diagnóstico:**
```python
with open(arquivo_html, 'rb') as f:
    raw = f.read()
# Detectar encoding
import chardet
resultado = chardet.detect(raw)
print(resultado['encoding'])
```

**Solução:** substituir `encoding='latin1'` pelo encoding detectado.

### Outliers não removidos corretamente (Calibração)

**Causa:** série com muitos zeros (instrumento offline) distorce IQR.

**Solução:** remover zeros antes do IQR:
```python
df = df[df['MED'] > 0]   # já implementado — verificar se célula foi executada na ordem
```

### Erro de EPANET após importar `.inp`

**Causas comuns:**
1. Nó isolado (sem tubulação conectada) — `Criando simulação.ipynb` não verifica conectividade
2. Tubulação com `NODENUM = NaN` (ver seção acima)
3. Unidade incorreta — verificar `[OPTIONS] Units LPS`

**Verificação de nós isolados:**
```python
nos_no_ini = set(rede_completa['NODENUM_INICIAL'].dropna())
nos_no_fim = set(rede_completa['NODENUM_FINAL'].dropna())
nos_conectados = nos_no_ini | nos_no_fim
nos_isolados = set(Nos['NODENUM']) - nos_conectados
print(f"Nós isolados: {len(nos_isolados)}")
```

---

## Dicas de Performance

### `Demanda.ipynb` — 451 células, execução lenta

- Executar apenas o bloco do sistema desejado (células não são interdependentes entre sistemas)
- `tqdm` está implementado em loops longos — acompanhar progresso pela barra

### Arquivos Excel grandes (faturamento ~789k linhas)

```python
# Leitura com tipos otimizados
dtypes = {
    'CO_INSCRICAO_IMOVEL': 'int32',
    'VOLUME_CONSUMIDO_TOTAL': 'float32',
}
df = pd.read_excel(arquivo, dtype=dtypes)
```

### Múltiplos sistemas sequenciais

Os notebooks não têm parâmetros — cada sistema requer ajuste manual dos caminhos. Para processar vários sistemas, editar e executar bloco a bloco, salvando resultados intermediários.

---

## Estrutura de Arquivos Esperada (por Sistema)

Antes de executar, verificar que os arquivos de entrada existem:

```
Rede bruta/{sistema}/
    └── Rede_{SYS}.xlsx              ← obrigatório para Rede.ipynb

Demanda bruta/{sistema}/
    ├── Ligacoes_{SYS}.xlsx          ← obrigatório para Demanda.ipynb
    ├── Dados de Volume Consumido*.xlsx
    ├── Conserto_*.xls
    └── Nos_*.xlsx

Extrator de arquivos/Entrada/{sistema}/
    ├── Pressão/*.html               ← obrigatório para Extrator.ipynb
    └── Vazão/*.html

Tabela Rugosidade x Idade - FF.xlsx  ← obrigatório na raiz
Diametro interno.xlsx                ← obrigatório na raiz
Diametro e Materias comerciais.xlsx  ← obrigatório na raiz
```
