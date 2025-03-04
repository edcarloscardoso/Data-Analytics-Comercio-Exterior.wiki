# 📊 Data-Analytics-Comercio-Exterior

## 📌 Introdução
Este projeto tem como objetivo processar e transformar dados brutos do **MDIC** (Ministério do Desenvolvimento, Indústria, Comércio e Serviços) sobre comércio exterior. O fluxo de dados segue um modelo de **camadas em medalhão** para garantir qualidade e acessibilidade, resultando na construção de dashboards no **Power BI**.

## 📥 Fonte dos Dados
Os dados foram obtidos a partir do site oficial do MDIC:
🔗 [Base de Dados Bruta - MDIC](https://www.gov.br/mdic/pt-br/assuntos/comercio-exterior/estatisticas/base-de-dados-bruta)

Os arquivos CSV são carregados e processados utilizando **Python (requests e pandas)**.

## 🔄 Transformações Realizadas
As seguintes transformações foram aplicadas para estruturar os dados:

### 🚀 Camadas do Modelo em Medalhão
- **Landing (Bronze)**: Armazena os arquivos brutos sem modificações.
- **Raw (Prata)**: Dados limpos, com estruturação básica e padronização de colunas.
- **Refined (Ouro)**: Dados prontos para análise, com substituição de códigos por nomes e ajustes finais.

### 🔧 Processamento e Limpeza
✅ **Conversão de Tipos:** Garantia de que colunas como datas e valores numéricos estejam corretamente tipadas.  
✅ **Renomeação de Colunas:** Uso de nomes padronizados e intuitivos.  
✅ **Substituição de Códigos por Nomes:** Exemplo: códigos de municípios convertidos para seus respectivos nomes.  
✅ **Padronização de Texto:** Ajuste de letras maiúsculas/minúsculas em colunas como nomes de países e municípios.  
✅ **Remoção de Duplicatas e Valores Nulos.**

📂 WORK_ENVIRONMENT  
├── 📂 datalake  
│ ├── 📂 landing  
│ ├─── 📄 EXP_2023_MUN.csv  
│ ├─── 📄 EXP_2023.csv  
│ ├─── 📄 EXP_2024_MUN.csv  
│ ├─── 📄 EXP_2024.csv  
│ ├─── 📄 IMP_2023_MUN.csv  
│ ├─── 📄 IMP_2023.csv  
│ ├─── 📄 IMP_2024_MUN.csv  
│ ├─── 📄 IMP_2024.csv  
│ ├─── 📄 NCM_SH.csv  
│ ├─── 📄 NCM.csv  
│ ├─── 📄 PAIS.csv  
│ ├─── 📄 UF_MUN.csv  
│ ├─── 📄 URF.csv  
│ ├─── 📄 VIA.csv  
│ ├── 📂 silver  
│ │ ├── 📄 exportacao_2023_m.csv  
│ │ ├── 📄 exportacao_2024_m.csv  
│ │ ├── 📄 exportacao_mun_2023_m.csv  
│ │ ├── 📄 exportacao_mun_2024_m.csv  
├── 📂 venv  
├── 📂 workflow  
│ ├── 📂 ingestion  
│ │ ├── 📄 workspace.ipynb  
│ ├── 📂 process  
│ │ ├── 📄 workspace_silver_exp_2023_m.ipynb  
│ │ ├── 📄 workspace_silver_exp_2024_m.ipynb  
│ │ ├── 📄 workspace_silver_exp_mun_2024_m.ipynb  
│ │ ├── 📄 workspace_silver_imp_2023.ipynb  
│ │ ├── 📄 workspace.ipynb  
│ │ ├── 📄 workspace_silver_exp_mun_2023_m.ipynb  
├── 📄 ingestao.md  
```

## 📊 Visualização dos Dados
Após o processamento, os dados refinados são integrados ao **Power BI** para gerar gráficos e insights sobre comércio exterior.

## ⚙️ Como Executar
1. Clone o repositório:
   ```bash
   git clone https://github.com/seu-usuario/mdic-data-pipeline.git
   ```
2. Instale as dependências:
   ```bash
   pip install -r requirements.txt
   ```
3. Execute os scripts ETL:
   ```bash
   python scripts/processar_dados.py
   ```
4. Carregue os dados no Power BI para análise.

---
💡 **Este projeto está em evolução. Novas otimizações e melhorias são bem-vindas!** 🚀
