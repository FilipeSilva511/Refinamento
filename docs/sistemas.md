# Status por Sistema

Inventário de dados disponíveis e arquivos produzidos para cada sistema de distribuição.

---

## Visão Geral

| Sistema | Sigla | Rede tratada | Demanda tratada | Modelo .inp | Calibração | Padrões .pat |
|---|---|:---:|:---:|:---:|:---:|:---:|
| Água Quente | AGQ/AGC | ✓ | ✓ | — | ✓ | ✓ |
| Brazlândia | BRZ | ✓ | ✓ | ✓ (txt) | ✓ | ✓ |
| Gama | GAM | ✓ | ✓ | — | ✓ | — |
| Paranoá-Itapoã | PRN/ITP | ✓ | ✓ | — | ✓ | ✓ |
| Recanto/Riacho Fundo II | RCE/RF2 | ✓ | ✓ | ✓ | ✓ | ✓ |
| Samambaia | SAM | — | — | — | ✓ | ✓ |
| São Sebastião | SBS | ✓ | — | — | — | — |
| Vicente Pires | VCP | ✓ | ✓ | ✓ | ✓ | ✓ |

---

## Água Quente (AGQ / AGC)

### Dados Disponíveis

**Rede bruta:** `Rede bruta/Agua Quente/`  
**Demanda bruta:** `Demanda bruta/Agua Quente/`

### Parâmetros de Modelagem

| Parâmetro | Valor |
|---|---|
| Macro total | 24.69 L/s |
| CANF total | 1.31 L/s |
| Método de perda | uniforme ponderada por consertos |

### Arquivos Produzidos

**Calibração:** `Calibração/Agua Quente/`
```
Calibração Pressão AQC.txt
Calibração Pressão AQC2.0.txt
Calibração Vazão AGQ.txt
```

**Padrões:** `Padrão de consumo/Agua Quente/Padrões criados/`

**Padrões VRP/Nível:** `Padrão VRPs_Nivel/Agua Quente/`

**Cavitação:** `Cavitação/Agua Quente/`

---

## Brazlândia (BRZ)

### Dados Disponíveis

**Rede bruta:** `Rede bruta/Brazlândia/`  
**Demanda bruta:** `Demanda bruta/Brazlândia/`

### Instrumentos de Campo

```
VRP.BRZ.001    VRP.BRZ.002    VRP.BRZ.003    VRP.BRZ.004    VRP.BRZ.005
PM1.DMC.BRZ.021    PM1.DMC.BRZ.022
PM1.PMC.BRZ.004
PM1.UDA.BRZ.001    PM1.UDA.BRZ.003    PM2.UDA.BRZ.003
ERE-BRZ-001
```

### Parâmetros de Modelagem

| Parâmetro | Valor |
|---|---|
| Método de perda | por UDA |
| UDAs | BRZ.001, BRZ.002, BRZ.003 |

### Arquivos Produzidos

**Modelo:** `Criando arquivo EPANET/Epanet/Brazlândia/Brazlândia.txt` (formato .inp, extensão .txt)

**Calibração:** `Calibração/Brazlândia/`
```
Calibração Pressão.txt
Calibração Pressão final.txt
Calibração Pressão 12horas.txt
Calibração Vazão.txt
Pressão/Excel tratado/
  PM1.DMC.BRZ.021.xlsx    PM1.DMC.BRZ.022.xlsx
  PM1.PMC.BRZ.004.xlsx    PM1.UDA.BRZ.001.xlsx
  PM1.UDA.BRZ.003.xlsx    PM2.UDA.BRZ.003.xlsx
  VRP.BRZ.001 J 0111 a 0112.xlsx     VRP.BRZ.001 M 0111 a 0112.xlsx
  VRP.BRZ.001 J 0208 a 0209.xlsx     VRP.BRZ.001 M 0208 a 0209.xlsx
  VRP.BRZ.002 J *.xlsx               VRP.BRZ.002 M *.xlsx
  ...
```

**Padrões VRP/Nível:** `Padrão VRPs_Nivel/Brazlândia/`
```
VRP.BRZ.001.txt    VRP.BRZ.002.txt    VRP.BRZ.003.txt
VRP.BRZ.004.txt    VRP.BRZ.005.txt
```

---

## Gama (GAM)

### Dados Disponíveis

**Rede bruta:** não presente (ausente em `Rede bruta/`)  
**Demanda bruta:** ausente (produz por UDA via dados de outras fontes)

### Parâmetros de Modelagem

| Parâmetro | Valor |
|---|---|
| Método de perda | por UDA com ponderação Thiessen |
| UDA.GAM.002 | 115.46 L/s |
| UDA.GAM.003 | 71.10 L/s |
| UDA.GAM.004 | 38.64 L/s |

### Arquivos Produzidos

**Calibração:** `Calibração/Gama/`

**Padrões VRP/Nível:** `Padrão VRPs_Nivel/Gama/`

---

## Paranoá-Itapoã (PRN / ITP)

### Dados Disponíveis

**Rede bruta:** `Rede bruta/Paranoá-Itapoã/`  
**Demanda bruta:** `Demanda bruta/Paranoá-Itapoã/`

### Parâmetros de Modelagem

| DMC | Macro (L/s) | Padrão |
|---|---|---|
| DMC1 | 14.42 | VZ1.DMC.PRN.001 |
| DMC2 | 25.70 | VZ1.DMC.PRN.002 |
| DMC3 | 34.97 | VZ1.DMC.PRN.003 |
| DMC4 | 30.75 | VZ1.DMC.PRN.004 |

Método de perda: por DMC (cada zona calculada independentemente).

### Arquivos Produzidos

**Calibração:** `Calibração/Paranoá-Itapoã/`
```
Calibração Pressão 01 a 08-04.txt
Calibração Pressão [versões semanais].txt
Calibração Vazão [versões].txt
```

**Padrões de consumo:** `Padrão de consumo/Paranoá - Itapoã/`
```
Padrão VZ1.DMC.PRN.001.pat      Padrão VZ1.DMC.PRN.001 novo.pat
Padrão VZ1.DMC.PRN.002.pat      Padrão VZ1.DMC.PRN.003.pat
Padrão VZ1.DMC.PRN.003 novo.pat Padrão VZ1.DMC.PRN.004.pat
Padrão VZ1.DMC.PRN.004 novo.pat Padrão VZ1.DMC.PRN.004 AJ2.pat
Padrão VZ1.DMC.PRN.004 AJ3.pat  Padrão itapoã AJ4.pat
Padrão RAP.PRP.001.pat
```

**Padrões VRP/Nível:** `Padrão VRPs_Nivel/Paranoá-Itapoã/`

**Cavitação:** `Cavitação/Paranoa/`

---

## Recanto das Emas / Riacho Fundo II (RCE / RF2)

Sistema mais desenvolvido — possui modelo reborn com 51.286 ligações ativas.

### Dados Disponíveis

**Rede bruta:** `Rede bruta/Recanto_Riacho2/Reborn/`  
**Demanda bruta:** `Demanda bruta/Recanto Riacho 2/Reborn/`  
**Atualização reborn:** `Atualização/Recanto Riacho 2/`

### Parâmetros de Modelagem

| Parâmetro | Valor |
|---|---|
| Macro total | 472.04 L/s |
| CANF total | 17.43 L/s |
| Ligações CANF | 1.075 |
| Consertos | 1.405 OSs |
| Nós | 16.614 |
| Ligações (base) | 49.709 |
| Ligações (reborn) | 1.577 |
| Total | 51.286 |
| Método de perda | uniforme ponderada por consertos |

### Consistência

```
Macro:              472.04 L/s
Demanda calculada:  471.96 L/s
Diferença:            0.08 L/s  ← 5 NODENUMs não encontrados
NODENUMs faltantes: [13543, 13544, 16517, 7252, 7616]
```

### Arquivos Produzidos

**Modelo:** `Criando arquivo EPANET/Epanet/Recanto_riacho2/Complemento RCE.inp`  
(demanda zerada — demanda aplicada via atualização)

**Atualização:** `Atualização/Recanto Riacho 2/Nos atualizados RCE RF2.xlsx`

**Calibração:** `Calibração/Recanto_Riacho2/`

**Padrões de consumo:** `Padrão de consumo/Recanto_riacho2/Padrões criados/`
```
Padrão ERE.RCE.001.pat     Padrão AAT.RCE.001.pat
Padrão DMC.RCE.001.pat     Padrão SAT.RCE.001.pat
Padrão EBO.RCE.001.pat
[versões AJ1-AJ4 para ajuste iterativo]
```

**Padrões VRP/Nível:** `Padrão VRPs_Nivel/Recanto-Riacho2/`

**Cavitação:** `Cavitação/Recanto Riacho/`

---

## Samambaia (SAM)

Sistema com cobertura de macromedição completa — 8 instrumentos de vazão.

### Instrumentos de Campo

```
VZ1.AAT.SAM.010    VZ1.AAT.SAM.030    VZ1.AAT.SAM.050
VZ1.DMC.SAM.005    VZ1.DMC.SAM.032
VZ1.VRP.SAM.001    VZ1.VRP.SAM.007    VZ1.VRP.SAM.014
```

### Arquivos Produzidos

**Calibração:** `Calibração/Samambaia/` (formato `.dat`)
```
Calibração Pressão 2026.dat
Calibração Vazão 2026.dat
```

**Padrões de consumo:** `Padrão de consumo/Samambaia/`
```
Padrão VZ1.AAT.SAM.010.pat    Padrão VZ1.AAT.SAM.030.pat
Padrão VZ1.AAT.SAM.050.pat    Padrão VZ1.DMC.SAM.005.pat
Padrão VZ1.DMC.SAM.032.pat    Padrão VZ1.VRP.SAM.001.pat
Padrão VZ1.VRP.SAM.007.pat    Padrão VZ1.VRP.SAM.014.pat
```

**Padrões VRP/Nível:** `Padrão VRPs_Nivel/Samambaia/`

> **Nota:** Samambaia não tem rede/demanda tratada no repositório. Apenas calibração e padrões produzidos a partir de dados de telemetria.

---

## São Sebastião (SBS)

### Dados Disponíveis

**Rede bruta:** `Rede bruta/São Sebastião/`

Sistema em estágio inicial. Rede bruta presente mas sem processamento completo.

---

## Vicente Pires (VCP)

Sistema mais completo — único com modelo `.inp` totalmente populado com demanda real por nó.

### Dados Disponíveis

**Rede bruta:** `Rede bruta/Vicente/`  
**Demanda bruta:** `Demanda bruta/Vicente/` + `Demanda bruta/Vicente/Reborn/`

### Parâmetros de Modelagem

| Parâmetro | Valor |
|---|---|
| Método de perda | por classificação de OS (cavalete/ramal/outros) |
| Pesos | cavalete: 1.54, ramal: 13.16, outros: 0.07 |

### Arquivos Produzidos

**Modelo:** `Criando arquivo EPANET/Epanet/Vicente/`
```
Vicente RV00.inp        ← modelo completo com demanda por nó
Vicente RV00 (2).inp    ← versão alternativa
```

Vicente RV00.inp é o modelo mais completo do repositório — possui demanda em L/s para cada nó no `[JUNCTIONS]` sem uso de padrão externo.

**Calibração:** `Calibração/Vicente Pires/`
```
Calibração Pressão semanal.txt
Calibração Pressão 0104-0804.txt
Calibração Pressão [versões múltiplas].txt
Calibração Vazão [versões].txt
```

**Padrões de consumo:** `Padrão de consumo/Vicente/`
```
Padrão VRP007.pat
Padrão VRP035.pat
```

**Padrões VRP/Nível:** `Padrão VRPs_Nivel/Vicente/`
```
Padrão de nivel VCP.pat
VRP007.txt    VRP035.txt
```

**Cavitação:** `Cavitação/Vicente/`

---

## Sistema de Esgoto

Modelo de rede de esgoto gerado pelo mesmo pipeline de `Criando simulação.ipynb`.

**Modelo:** `Criando arquivo EPANET/Epanet/Esgoto/Simulação Esgoto.inp`
