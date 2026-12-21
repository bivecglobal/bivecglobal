# BIVEC Open Lab

*Laboratorio abierto de psicometría en español, microdatos conductuales (0 PII), manuales técnicos citables con DOI, 8 calculadoras APA 7 para tesis y seguridad clínica Humano-IA para Latinoamérica, España y Estados Unidos.*

[![Portal Oficial](https://img.shields.io/badge/Portal-somosbivec.com-0F766E?style=flat-square)](https://somosbivec.com/)
[![DOI BF-ES](https://img.shields.io/badge/DOI_BF--ES-10.5281%2Fzenodo.25072172-1e3a8a?style=flat-square)](https://doi.org/10.5281/zenodo.25072172)
[![DOI PHQ/GAD](https://img.shields.io/badge/DOI_PHQ%2FGAD-10.6084%2Fm9.figshare.35444722-1e3a8a?style=flat-square)](https://doi.org/10.6084/m9.figshare.35444722)
[![Hugging Face](https://img.shields.io/badge/Hugging_Face-bivec--open--lab-FFD21E?style=flat-square&logoColor=black)](https://huggingface.co/bivec-open-lab)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0001--3526--946X-475569?style=flat-square)](https://orcid.org/0009-0001-3526-946X)

| Qué necesitas hacer ahora | Acceso Directo Oficial | Contenido |
| :--- | :--- | :--- |
| **Aplicar tests psicométricos gratis** | [**Big Five (BF-ES)**](https://somosbivec.com/test-big-five-es/) · [**PHQ-9 / GAD-7**](https://somosbivec.com/test-phq-gad-es/) · [**Holland Vocacional**](https://somosbivec.com/test-orientacion-vocacional/) | Aplicación gratuita sin registro en celular y PC, informe imprimible y calificación grupal CSV. |
| **Usar 8 calculadoras APA 7 para tesis** | [**Suite Estadística Abierta (`somosbivec.com/herramientas/`)**](https://somosbivec.com/herramientas/) | V de Aiken, Alfa de Cronbach y Omega de McDonald, RCI/MCID, potencia estadística y tablas listas en APA 7. |
| **Descargar manuales PDF, Excel y SPSS** | [**Guía Big Five**](https://somosbivec.com/big-five/) · [**Guía PHQ/GAD**](https://somosbivec.com/phq-gad/) · [**Guía Vocacional**](https://somosbivec.com/orientacion-vocacional/) | Manuales técnicos con DOI DataCite (Zenodo y Figshare), cuadernillos A4 y sintaxis SPSS/R/Python. |
| **Conectar IA sin alucinaciones (MCP)** | [**`bivec-psychometrics` (Python + MCP)**](https://github.com/bivecglobal/bivec-psychometrics) · [**`api.somosbivec.com`**](https://api.somosbivec.com/) | Servidor MCP determinista y datasets abiertos en Hugging Face con arquitectura 0 PII. |
| **Auditar constancias criptográficas** | [**Verificador Público `/v/` (`ES256` + `OpenTimestamps`)**](https://somosbivec.com/v/) | Verificación offline de integridad de muestras y protocolos sin revelar identidad. |

---

## Repositorios Oficiales y Datasets Abiertos

| Repositorio / Dataset | Qué incluye | Enlace Web / DOI |
| :--- | :--- | :--- |
| [**`test-big-five-es`**](https://github.com/bivecglobal/test-big-five-es) | Manual BF-ES v1.3.0 (39 págs.), 120 ítems, 30 facetas, baremos (N = 2.518), Excel, SPSS, Python y R | [`10.5281/zenodo.25072172`](https://doi.org/10.5281/zenodo.25072172) |
| [**`bivec-phq-ads-es`**](https://github.com/bivecglobal/bivec-phq-ads-es) | Manual PHQ-9, PHQ-8, GAD-7 y PHQ-ADS (37 págs.), baremos hispanos (N = 275.908), RCI/MCID, FHIR/LOINC | [`10.6084/m9.figshare.35444722`](https://doi.org/10.6084/m9.figshare.35444722) |
| [**`bivec-vocacional-riasec-es`**](https://github.com/bivecglobal/bivec-vocacional-riasec-es) | Orientación Vocacional Holland (O*NET Mini-IP, 30 ítems), cruce Big Five, pasarela CINE-F en 22 países, Word y SPSS | [somosbivec.com/orientacion-vocacional/](https://somosbivec.com/orientacion-vocacional/) |
| [**`bivec-psychometrics`**](https://github.com/bivecglobal/bivec-psychometrics) | Paquete Python (0 dependencias) + Servidor MCP oficial (7 herramientas y 4 recursos) + Colab | [api.somosbivec.com](https://api.somosbivec.com/) |
| [**`bivecglobal.github.io`**](https://github.com/bivecglobal/bivecglobal.github.io) | Código fuente abierto del portal `somosbivec.com`, 8 calculadoras APA 7 y protocolo `llms.txt` | [somosbivec.com](https://somosbivec.com/) |
| [**Hugging Face: `open-norms-es`**](https://huggingface.co/datasets/bivec-open-lab/open-norms-es) | Tablas normativas hispanas abiertas en Parquet/CSV, crosswalk WHO-5/PROMIS T y pasarela vocacional | `CC BY 4.0` |
| [**Hugging Face: `bivec-clinical-safety-eval-es`**](https://huggingface.co/datasets/bivec-open-lab/bivec-clinical-safety-eval-es) | Benchmark determinista de seguridad clínica IA en español (400 casos sintéticos, 0 PII, alerta Ítem 9) | `CC BY 4.0` |

---

## Arquitectura Institucional (3 Pilares Permanentes)

1. **Instrumentos Abiertos:** escalas psicométricas estandarizadas con autorización explícita para tesis (DSpace), consulta profesional e investigación, diseñadas con captura anónima de tiempos de respuesta (50 ms) y escolaridad censal ISCED de 4 niveles.
2. **Datos, Manuales y Observatorio:** manuales técnicos citables indexados en OpenAlex (`W7250721713` y `W7253333316`), DataCite, Zenodo y Figshare, junto con repositorios reproducibles y evaluación abierta de modelos de lenguaje en español.
3. **Herramientas y Estándares:** calculadoras estadísticas APA 7 y protocolo de integridad verificable `ES256` + `OpenTimestamps` con declaración transparente de límites metodológicos y uso de IA (COPE / ICMJE).

**Dirección científica:** Jaime Alexander Imbaquingo Castro ([ORCID `0009-0001-3526-946X`](https://orcid.org/0009-0001-3526-946X) · [Google Scholar](https://scholar.google.com/citations?user=mNEt-mgAAAAJ)) · **Contacto:** `somosbivec@gmail.com` · **Web oficial:** [https://somosbivec.com/](https://somosbivec.com/)
