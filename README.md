# 📊 IBM HR Analytics: Atrito de Empregados (Turnover) e Performance

**Projeto Integrador A3 · Data Warehouse para People Analytics**
Universidade São Judas Tadeu, Campus Mooca · Engenharia de Dados (0005464) e Administração de Dados (0005100) · 2026

![Banner do projeto](docs/img/banner_preview.jpg)

> Banner completo (90x120 cm): [PDF](07_banner/Banner_A3_90x120cm.pdf) · [PNG](07_banner/Banner_A3_90x120cm.png) · [PPTX editável](07_banner/Banner_A3_90x120cm_editavel.pptx)

## 📝 Sobre o projeto
O turnover é um desafio de mercado: perder talentos gera custos de rescisão e reposição, equipes desfalcadas e perda de conhecimento. O projeto analisa os dados de RH da IBM para identificar **os fatores associados ao atrito de empregados** (hora extra, remuneração, distância de casa, satisfação no trabalho) e a **performance** da equipe. Para dar contexto real, a análise interna é cruzada com o mercado de trabalho brasileiro (API do IBGE) e com rankings internacionais de salário e custo do trabalho.

O resultado é um **Data Warehouse** (modelo dimensional, com controle de acesso por perfil e RLS) e um **painel de BI** que apoia decisões de RH e estratégias de retenção.

**Alguns números da base IBM (após remover duplicatas):** 1.470 colaboradores · 237 desligados · taxa de atrito de 16,1%.

## 🗂️ Estrutura do repositório
| Pasta | Conteúdo |
|---|---|
| [`01_bases_de_dados/`](01_bases_de_dados) | Bases usadas no projeto: `dados_para_powerbi.xlsx` (tabelas finais para o BI), `db_a3_engenharia_de_dados.xlsx` (rankings de salário e custo do trabalho) e `projeto_a3.db` (banco SQLite de homologação) |
| [`02_tratamento_etl/`](02_tratamento_etl) | **Tratamento de dados (ETL).** `A3_ETL.ipynb` é a etapa de extração e transformação; `Projeto_IBM_exploracao_inicial.ipynb` é a exploração inicial da base |
| [`03_data_warehouse/`](03_data_warehouse) | `Star_schema_RLS.ipynb`: modelo estrela, carga no banco, perfis de acesso e RLS |
| [`04_autenticacao/`](04_autenticacao) | `tela_login.py`: protótipo da tela de login e cadastro (Tkinter) |
| [`05_power_bi/`](05_power_bi) | Painel de BI, **versionado em ordem cronológica** (v01 a v10, veja abaixo) |
| [`06_apresentacoes/`](06_apresentacoes) | Apresentações do squad |
| [`07_banner/`](07_banner) | Banner da mostra de trabalhos (90x120 cm) |
| [`docs/`](docs) | Relatórios de entrega e imagens de apoio (prints do MySQL com a consulta do gestor e o bloqueio de RLS) |

## 🔄 Fluxo dos dados
1. **Fontes:** IBM HR Analytics (Kaggle), API SIDRA do IBGE e dois rankings internacionais da Trading Economics (salário médio anual e custo do trabalho, 30 países).
2. **Extração e transformação (Python + Pandas):** limpeza, tradução e padronização dos cargos (De-Para IBM x IBGE), criação de faixas etárias e salariais, conversão do salário do IBGE para dólar.
3. **Carga:** modelo dimensional (`fato_ibm`, `dim_cargo_ibm`, `fato_ibge`, `ranking_custo`, `ranking_salario`, `id_pais`).
4. **Governança:** perfis de acesso por área, RLS e versionamento em GitHub.
5. **Painel de BI (Power BI):** páginas *Geral*, *Motivos a ter atrito*, *Mercado de trabalho* e *Resumo Executivo*.

## 📈 Painel de BI: histórico de versões
Os arquivos em [`05_power_bi/`](05_power_bi) estão numerados pela data do commit em que cada versão entrou no repositório. **A versão mais recente é a `v10`.**

| Versão | Data | Páginas | O que mudou |
|---|---|---|---|
| v01 | 23/09/2026 | Página 1 | Primeiro registro do BI |
| v02 | 07/10/2026 | 2 páginas | Segunda página de visuais |
| v03 | 04/11/2026 | Motivos a ter atrito | Página de motivos de atrito |
| v04 | 09/11/2026 | Mercado de trabalho + Motivos | Análise de mercado |
| v05 | 10/11/2026 | Motivos, Mercado, Geral | Página Geral |
| v06 | 11/11/2026 | Motivos, Mercado, Geral | Botão de filtro na página |
| v07 | 17/11/2026 | Geral, Motivos, Mercado | Filtros e novos gráficos nas três páginas |
| v08 | 18/11/2026 | Geral, Motivos, Mercado | Cartões e trabalho nos filtros |
| v09 | 26/11/2026 | + Resumo Executivo | Aba de Resumo Executivo e ajustes de formatação dos cartões |
| v10 | 02/12/2026 | Geral, Motivos, Mercado, Resumo Executivo | Página de mercado de trabalho atualizada |

> O painel lê os dados de `dados_para_powerbi.xlsx` (não direto do MySQL).

## 🛠️ Tecnologias
Python · Pandas · SQLAlchemy · Jupyter · Kaggle (kagglehub) · API SIDRA/IBGE · MySQL e SQLite · Power BI · Tkinter

## 🚀 Como executar
```bash
git clone https://github.com/cainhoquirino/A3_seg_ter.git
cd A3_seg_ter
pip install pandas requests kagglehub sqlalchemy openpyxl jupyter
```
Abra os notebooks pela ordem das pastas: `02_tratamento_etl/A3_ETL.ipynb` e depois `03_data_warehouse/Star_schema_RLS.ipynb`. Os caminhos dos arquivos de dados já apontam para `01_bases_de_dados/`. Para ver o painel, abra o arquivo `.pbix` mais recente em `05_power_bi/` com o Power BI Desktop.

## 🚧 Status
- [x] Extração de dados (Kaggle e API do IBGE)
- [x] Tratamento de dados (ETL)
- [x] Data Warehouse com perfis de acesso e RLS
- [x] Protótipo de autenticação
- [x] Painel de BI (em finalização: padronização de filtros, botões e estética)

## 👥 Squad
| Integrante | Contribuição |
|---|---|
| Andressa Medeiros Oliveira | Python e ETL |
| Bruno Vinicius de Almeida | BI: Pesquisa de mercado |
| Caio Quirino | Introdução do projeto e banco de dados |
| João Felipe Pereira | BI: página Geral |
| Pedro Henrique Garcia Bronzeri | BI: Motivos a ter atrito |
| Pedro Guedes | Escolha das tabelas |

**Orientador:** Prof. Raulison Resende · **Professores teóricos:** Prof. Iara Maria e Prof. Rodrigo Bossini · **Coordenadora de curso:** Prof. Érika Lopes
