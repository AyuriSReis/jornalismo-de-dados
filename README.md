<div align="center">
  <img src="./assets/repo-banner.svg" width="100%" alt="Jornalismo de Dados & Ciência Aplicada" />
  <br/><br/>
  <a href="https://github.com/AyuriSReis"><img src="https://img.shields.io/badge/PERFIL-AYURI%20REIS-10141B?style=for-the-badge&labelColor=DC2626" alt="Autor" /></a>&nbsp;
  <a href="https://ayurisreis.github.io/portfolio/"><img src="https://img.shields.io/badge/WEB-PORTF%C3%93LIO%20INTERATIVO-10141B?style=for-the-badge&labelColor=171C26" alt="Portfólio" /></a>&nbsp;
  <a href="https://mais.opovo.com.br/reportagens-especiais/policiais-seguranca-publica/2025/06/09/letais-violentos-e-intencionais-os-crimes-contra-policiais-no-ceara.html"><img src="https://img.shields.io/badge/%E2%98%85%20PR%C3%8AMIO%20ABRAMO%202025-VENCEDOR%20DADOS%20ABERTOS-10141B?style=for-the-badge&labelColor=D97706" alt="Prêmio Abramo 2025" /></a>&nbsp;
  <a href="./notebooks"><img src="https://img.shields.io/badge/NOTEBOOKS-17%20ARQUIVOS%20.IPYNB-10141B?style=for-the-badge&labelColor=171C26" alt="Notebooks" /></a>
</div>
<br/>

Repositório central de **Ciência de Dados, Engenharia de Dados (ETL), Visão Computacional, Geoprocessamento e Análise Estatística** aplicadas a investigações jornalísticas de interesse público desenvolvidas por **Ayuri Reis** na **Central de Dados O POVO+**.

Todos os estudos seguem princípios rigorosos de **reprodutibilidade científica**, **auditoria de dados públicos** e **transparência metodológica**, reunindo:
- 📓 **17 Jupyter Notebooks (`.ipynb`) em Python** prontos para inspeção direta no GitHub ou execução no Google Colab;
- 🗄️ **19 Conjuntos de Dados** tratados (CSV, Parquet, GeoJSON, Shapefiles, XLSX) provenientes de bases governamentais e pedidos inéditos via **Lei de Acesso à Informação (LAI)**;
- 📐 **Documentação Metodológica** detalhando pipelines de limpeza, cruzamento, inferência e visualização.

---

## 🏆 Destaque Premiado Nacionalmente

> **Vencedor do Prêmio Cláudio Weber Abramo de Jornalismo de Dados 2025 (Categoria Dados Abertos)**  
> A investigação [*"Letais, violentos e intencionais: os crimes contra policiais no Ceará"*](https://mais.opovo.com.br/reportagens-especiais/policiais-seguranca-publica/2025/06/09/letais-violentos-e-intencionais-os-crimes-contra-policiais-no-ceara.html) conquistou o principal prêmio de jornalismo de dados do Brasil — feito inédito para a imprensa cearense — pelo rigor metodológico, uso estratégico da LAI e abertura integral de código e bases.
> - **Código Python:** [`notebooks/16_crimes_contra_policiais_ceara_premiada.ipynb`](./notebooks/16_crimes_contra_policiais_ceara_premiada.ipynb)
> - **Base de Dados:** [`bases-de-dados/mortes-policiais-ceara-2013-2025`](./bases-de-dados/mortes-policiais-ceara-2013-2025)

---

## 🛠️ Stack Tecnológica & Competências Demonstradas

| Domínio Técnico | Tecnologias, Bibliotecas & Métodos Aplicados nos Projetos |
| :--- | :--- |
| **Análise & Manipulação de Dados** | `Python`, `Pandas`, `NumPy`, `Polars`, processamento de microdados massivos (`Parquet`, `CSV`), higienização léxica e cruzamento relacional |
| **Visão Computacional & IA** | `YOLOv8 (Ultralytics)`, `EasyOCR`, `OpenCV` — detecção híbrida de objetos e texto em milhares de frames de transmissão esportiva ao vivo |
| **Geoprocessamento & Análise Espacial** | `GeoPandas`, `Shapely`, `Folium`, `QGIS`, conversão de memoriais descritivos legislativos em polígonos georreferenciados (`GeoJSON`, `Shapefile`, `NDVI`) |
| **Visualização de Dados (DataViz)** | `Plotly`, `Matplotlib`, `Seaborn`, mapas coropléticos interativos, treemaps e séries temporais |
| **Engenharia de Dados & Coleta** | Pipelines de `ETL`, `Web Scraping`, consumo de APIs governamentais (`BCB`, `INMET`, `INEP`, `Datasus`, `CAPES`, `OFAC`) e auditoria via **LAI** |

*(Para o sistema assíncrono de ingestão e dashboard eleitoral em tempo real da API do TSE, acesse o repositório dedicado: [**`AyuriSReis/apurador-tse-realtime`**](https://github.com/AyuriSReis/apurador-tse-realtime)).*

---

## 📁 Estrutura do Repositório

```text
jornalismo-de-dados/
├── notebooks/                 # 17 Jupyter Notebooks (.ipynb) com os códigos Python completos
├── bases-de-dados/            # 19 diretórios com datasets brutos e tratados (CSV, GeoJSON, XLSX, ZIP)
├── codigos-e-metodologias/    # Catálogo metodológico com links diretos para GitHub e Google Colab
└── levantamentos/             # Documentação das bases originais e protocolos obtidos via LAI
```

- 📓 [**Ver todos os Notebooks Python (`./notebooks`)**](./notebooks)
- 🗄️ [**Explorar as Bases de Dados (`./bases-de-dados`)**](./bases-de-dados)
- 📐 [**Catálogo Metodológico (`./codigos-e-metodologias`)**](./codigos-e-metodologias)
- 🏛️ [**Levantamentos Originais & LAI (`./levantamentos`)**](./levantamentos)

---

## 🔬 Catálogo Completo de Investigações, Notebooks e Bases

| # | Data | Investigação / Reportagem | Stack & Metodologia | Notebook (`.ipynb`) | Colab | Base de Dados |
| :-: | :---: | :--- | :--- | :---: | :---: | :---: |
| **01** | 04/2026 | [**A cada R$ 100 em golpes no Pix, instituições devolvem apenas R$ 8,90**](https://mais.opovo.com.br/reportagens-especiais/2026/07/24/a-cada-rs-100-em-golpes-no-pix-instituicoes-devolvem-apenas-rs-890.html) | Auditoria estatística da série histórica do MED/Banco Central (2022–2026): R$ 24,52 bi desviados, 70,6% de rejeição bancária e 8,9% de recuperação. | [Ver `.ipynb`](./notebooks/01_fraudes_pix_med_bcb.ipynb) | [Colab](https://colab.research.google.com/drive/1LGPReewEukphiZ1rqiYFPKSTXA5HkcOh) | [`fraudes-pix`](./bases-de-dados/fraudes-pix) |
| **02** | 05/2026 | [**Convocado, mas distante do auge: números de Neymar evidenciam declínio no fim da carreira**](https://mais.opovo.com.br/reportagens-especiais/2026/05/19/convocado-mas-distante-do-auge-numeros-de-neymar-evidenciam-declinio-no-fim-da-carreira.html) | Sports Analytics comparativo (Neymar vs. Messi e CR7), cruzando eficiência em jogos decisivos com mapeamento anatômico de lesões (2009–2026). | [Ver `.ipynb`](./notebooks/02_dossie_neymar_analytics.ipynb) | [Colab](https://colab.research.google.com/drive/1GpjBG8eXcK_2s1c1V-cW3BXpxB_0qgc7?usp=sharing) | [`dados-neymar`](./bases-de-dados/dados-neymar) |
| **03** | 05/2026 | [**Patentes: por que o Brasil produz ciência, mas não transforma em mercado?**](https://mais.opovo.com.br/reportagens-especiais/avaliacao-universidades/2026/05/18/patentes-por-que-o-brasil-produz-ciencia-mas-nao-transforma-em-mercado.html) | Extração e cruzamento de indicadores de propriedade intelectual do INPI e WIPO, mapeando a liderança universitária cearense e gargalos de mercado. | [Ver `.ipynb`](./notebooks/03_patentes_inovacao_inpi_wipo.ipynb) | [Colab](https://colab.research.google.com/drive/1WB3HVn2XIBiBDiolUwPozCg-BwHZb31P?usp=sharing) | [`patentes`](./bases-de-dados/patentes) |
| **04** | 04/2026 | [**Ceará fortalece pesquisa e amplia presença na elite da pós-graduação brasileira**](https://mais.opovo.com.br/reportagens-especiais/avaliacao-universidades/2026/04/01/ceara-fortalece-pesquisa-e-amplia-presenca-na-elite-da-pos-graduacao-brasileira.html) | Análise da Avaliação Quadrienal da CAPES/MEC (2021–2024), modelando evolução de conceitos (notas 6 e 7) e assimetrias regionais. | [Ver `.ipynb`](./notebooks/04_avaliacao_pos_graduacao_capes.ipynb) | [Colab](https://colab.research.google.com/drive/1MzomSrwm1VJ-qLRsEhSd5l6kNknBfAFX?usp=sharing) | [`capes`](./bases-de-dados/capes) |
| **05** | 03/2026 | [**Exclusivo: torcedor foi exposto a BETs em mais de 45% do tempo da final do Cearense**](https://mais.opovo.com.br/reportagens-especiais/risco-bet/2026/03/15/exclusivo-torcedor-foi-exposto-a-bets-em-50-do-tempo-da-final-do-cearense.html) | **Visão Computacional híbrida (`YOLOv8` + `EasyOCR`)** aplicada a +6 mil frames de transmissão ao vivo para cronometrar exposição de casas de apostas. | [Ver `.ipynb`](./notebooks/05_visao_computacional_bets_yolov8_ocr.ipynb) | [Colab](https://colab.research.google.com/drive/1F4-XMDb66LzQRpxVLlH7husM8YzbKD6d?usp=sharing) | [`final-cearense-2026`](./bases-de-dados/final-cearense-2026) |
| **06** | 01/2026 | [**Ondas de calor: o planeta no limite**](https://mais.opovo.com.br/reportagens-especiais/calor-impactos-economia-meio-ambiente/2026/01/27/ondas-de-calor-o-planeta-no-limite.html) | Processamento de série histórica meteorológica em Parquet do INMET (2015–2025) para detecção de anomalias térmicas e ondas de calor por município. | [Ver `.ipynb`](./notebooks/06_ondas_de_calor_inmet_2015_2025.ipynb) | [Colab](https://colab.research.google.com/drive/18dcBwrq1qEbw2pLcw8fDn4hVlmlMxHVI?usp=sharing) | [`ondas-de-calor`](./bases-de-dados/ondas-de-calor) |
| **07** | 01/2026 | [**Impunidade em números: 344 roubos de celular para um indiciamento no Ceará**](https://mais.opovo.com.br/reportagens-especiais/roubo-celulares/2026/01/22/impunidade-em-numeros-344-roubos-de-celular-para-um-indiciamento-no-ceara.html) | Cruzamento de três bases obtidas via LAI (roubos, restituições e indiciamentos entre 2017–2025), revelando taxa de indiciamento de apenas 0,29%. | [Ver `.ipynb`](./notebooks/07_impunidade_roubos_celulares_ceara.ipynb) | [Colab](https://colab.research.com/drive/1ktt2H_wxMyc9_3awKPUOXMjB4-HvwcuT?usp=sharing) | [`roubos-celulares`](./bases-de-dados/roubos-celulares) |
| **08** | 12/2025 | [**Inédito: o mapa das 110 áreas excluídas pelos vereadores no Plano Diretor**](https://mais.opovo.com.br/reportagens-especiais/plano-diretor-fortaleza/2025/12/15/inedito-o-mapa-das-110-areas-excluidas-pelos-vereadores-no-plano-diretor.html) | **ETL Geoespacial**: extração automatizada de coordenadas em PDFs legislativos (PLC 0049/2025) e conversão em 114 polígonos georreferenciados. | [Ver `.ipynb`](./notebooks/08_etl_geoespacial_plano_diretor_fortaleza.ipynb) | [Colab](https://colab.research.google.com/drive/1A92VUjvTfXSwjkSxEAZ0P6sKgTuSPc5N?usp=sharing) | [`plano-diretor-mapas`](./bases-de-dados/plano-diretor-mapas) |
| **09** | 09/2025 | [**O que está por trás dos 571 jovens que abusam sexualmente de crianças e adolescentes no Ceará**](https://mais.opovo.com.br/reportagens-especiais/infancia-violencia-sexual/2025/09/29/o-que-esta-por-tras-dos-571-jovens-que-abusam-sexualmente-de-criancas-e-adolescentes-no-ceara.html) | Análise exploratória e demográfica de microdados inéditos obtidos via LAI (2009–2024) sobre menores indiciados por crimes sexuais. | [Ver `.ipynb`](./notebooks/09_violencia_sexual_indiciados_ceara.ipynb) | [Colab](https://colab.research.google.com/drive/15VS9g7qcNmR2F2zvPNmKY5JRBZgSYVOQ?usp=sharing) | [`abusos-sexuais-cometidos-por-menores`](./bases-de-dados/abusos-sexuais-cometidos-por-menores) |
| **10** | 09/2025 | [**Estado do Ceará não sabe (e não registra) quem abusa sexualmente de crianças**](https://mais.opovo.com.br/reportagens-especiais/2025/09/08/estado-do-ceara-nao-sabe-ou-nao-registra-quem-abusa-sexualmente-de-criancas.html) | Auditoria de qualidade de dados de segurança pública via LAI: comprovação de que 97% dos registros omitem o vínculo entre vítima e agressor. | [Ver `.ipynb`](./notebooks/10_violencia_sexual_vitimas_ceara.ipynb) | [Colab](https://colab.research.google.com/drive/17obWeRgdg31eTtrTWbyyXsZ5Bf8Dsl8-?usp=sharing) | [`violencia-sexual-menores`](./bases-de-dados/violencia-sexual-menores) |
| **11** | 08/2025 | [**Perseguição obsessiva: mais de 7 mil mulheres foram vítimas no Ceará**](https://mais.opovo.com.br/reportagens-especiais/stalking-perseguicao-crime-stalker/2025/08/19/perseguicao-obsessiva-mais-de-7-mil-mulheres-foram-vitimas-no-ceara.html) | Modelagem de perfil demográfico, sazonalidade e distribuição espacial de vítimas e indiciados por *stalking* (2021–2025) via LAI/SUPESP. | [Ver `.ipynb`](./notebooks/11_crimes_stalking_ceara.ipynb) | [Colab](https://colab.research.google.com/drive/1L-aj2juebT4thoTT0Q56cdqQBtwPvk-3?usp=sharing) | [`stalking`](./bases-de-dados/stalking) |
| **12** | 08/2025 | [**Vida que renova: desafios e esperança no sistema brasileiro de transplantes**](https://mais.opovo.com.br/reportagens-especiais/transplantes-orgaos/2025/08/09/vida-que-renova-desafios-e-esperanca-no-sistema-brasileiro-de-transplantes.html) | Série histórica de 10 anos do Datasus (2015–2025) avaliando evolução temporal e desigualdade regional na realização de transplantes no Brasil. | [Ver `.ipynb`](./notebooks/12_sistema_brasileiro_transplantes_datasus.ipynb) | [Colab](https://colab.research.google.com/drive/11FfKGq63xMTtl6fQdNJdYXmb8QVibp0t?usp=sharing) | [`transplantes-de-orgaos`](./bases-de-dados/transplantes-de-orgaos) |
| **13** | 08/2025 | [**Enem 2024: Rede estadual do Ceará é a 10ª do País; privada e federal têm maiores médias**](https://mais.opovo.com.br/reportagens-especiais/2025/08/02/enem-2024-rede-estadual-do-ceara-e-a-10-do-pais-privada-e-federal-tem-maiores-medias.html) | Processamento em Python dos microdados brutos do ENEM 2024 (INEP), estratificando médias por UF, dependência administrativa e área do conhecimento. | [Ver `.ipynb`](./notebooks/13_microdados_enem_2024_uf_dependencia.ipynb) | [Colab](https://colab.research.google.com/drive/1NehIHxoZw_ZutKlRWhqe7XMhywdX5pxG?usp=sharing) | [`enem-escolas-2024`](./bases-de-dados/enem-escolas-2024) |
| **14** | 07/2025 | [**De assassinos a corruptos: a lista da Lei Magnitsky, aplicada contra Alexandre de Moraes por Trump**](https://mais.opovo.com.br/reportagens-especiais/2025/07/31/de-assassinos-a-corruptos-a-lista-da-lei-magnitsky-aplicada-contra-alexandre-de-moraes-por-trump.html) | Raspagem, higienização e enriquecimento da lista global de sanções da OFAC/EUA (*Global Magnitsky Act*) cruzada com a base *OpenSanctions*. | [Ver `.ipynb`](./notebooks/14_sancoes_lei_magnitsky_ofac.ipynb) | [Colab](https://colab.research.google.com/drive/1iGTiBQDgh5IE-IDOYn-h4p4Fpn_TFcyu?usp=sharing) | [`lei-magnitsky`](./bases-de-dados/lei-magnitsky) |
| **15** | 06/2025 | 🏆 [**Letais, violentos e intencionais: os crimes contra policiais no Ceará**](https://mais.opovo.com.br/reportagens-especiais/policiais-seguranca-publica/2025/06/09/letais-violentos-e-intencionais-os-crimes-contra-policiais-no-ceara.html) | **Reportagem Vencedora do Prêmio Cláudio Weber Abramo 2025.** Análise de 12 anos de registros via LAI (SSPDS/CE) sobre mortalidade policial. | [Ver `.ipynb`](./notebooks/16_crimes_contra_policiais_ceara_premiada.ipynb) | [Colab](https://colab.research.google.com/drive/1lYLQ7MNNgHT0mkviNGWWS0tl5fipu2I6?usp=sharing) | [`mortes-policiais-ceara-2013-2025`](./bases-de-dados/mortes-policiais-ceara-2013-2025) |
| **16** | 06/2025 | [**Suicídio de policiais: o véu de mortes que recai sobre agentes de segurança**](https://mais.opovo.com.br/reportagens-especiais/policiais-seguranca-publica/2025/06/16/suicidio-de-policiais-o-veu-de-mortes-que-recai-sobre-agentes-de-seguranca.html) | Investigação estatística via LAI sobre letalidade autoinfligida e saúde mental entre agentes de segurança pública no Ceará (2013–2025). | [Ver `.ipynb`](./notebooks/17_suicidios_policiais_ceara.ipynb) | [Colab](https://colab.research.google.com/drive/1NmVDpDh2jqCr6HsF6PD7dPJnBhyE66hL) | [`suicidios-policiais-ceara-2013-2025`](./bases-de-dados/suicidios-policiais-ceara-2013-2025) |
| **17** | 05/2025 | [**"Vivíamos no esgoto": invasões no Parque do Cocó expõem problemas de habitação em Fortaleza**](https://mais.opovo.com.br/reportagens-especiais/rio-coco-parque-do-coco-tensoes/2025/05/26/viviamos-no-esgoto-invasoes-no-parque-do-coco-expoem-problemas-de-habitacao-em-fortaleza.html) | **Geoprocessamento (`GeoPandas` + `NDVI`)**: cruzamento de shapefiles de unidades de conservação, zonas de dunas e manchas de ocupação urbana. | [Ver `.ipynb`](./notebooks/15_geoprocessamento_parque_coco_shapefiles.ipynb) | [Colab](https://colab.research.google.com/drive/1MZ7OKnO2IqbrFp4hQGqfZeLDdFMRU-Wb?usp=sharing) | [`dados-geoespaciais-regiao-coco`](./bases-de-dados/dados-geoespaciais-regiao-coco) |
| **18** | 05/2025 | [**Preço comparado: valor médio nos supermercados salta até 93%**](https://mais.opovo.com.br/reportagens-especiais/preco-comparado-supermercados/2025/05/21/preco-comparado-valor-medio-nos-supermercados-salta-ate-93-nos-itens-acima-da-inflacao.html) | Pipeline de monitoramento de inflação local e variação de preços da cesta básica em parceria com o Procon Fortaleza. | — | [Arquitetura Figma](https://www.figma.com/board/lrhPiEbPjtP7XC4oh9YkeG/Pre%C3%A7o-comparado-NE?node-id=0-1) | [Documentação](./levantamentos) |
| **19** | 03/2025 | [**Áreas verdes em Fortaleza**](https://mais.opovo.com.br/reportagens-especiais/areas-verdes-em-fortaleza) | Mapeamento georreferenciado (`GeoJSON` + planilhas por bairro) da perda de zonas ambientais em 13 bairros de Fortaleza. | — | — | [`areas-verdes`](./bases-de-dados/areas-verdes) |
| **20** | 01/2025 | [**Tráfico de animais silvestres no Ceará**](https://mais.opovo.com.br/reportagens-especiais/trafico-de-animais) | Levantamento via LAI junto ao IBAMA/CETRAS-CE (2018–2024) mapeando apreensões, espécies traficadas e destinação de fauna. | — | — | [`cetras`](./bases-de-dados/cetras) |

---

## 📬 Contato & Links Profissionais

- **Autor:** Ayuri Reis — Cientista de Dados & Jornalista de Dados
- **Portfólio Interativo:** [Repositório & Site Portfólio](https://github.com/AyuriSReis/portfolio)
- **LinkedIn:** [linkedin.com/in/ayuri-reis-026317345](https://www.linkedin.com/in/ayuri-reis-026317345/)
- **E-mail:** [areiscontatoprofissional@gmail.com](mailto:areiscontatoprofissional@gmail.com)
