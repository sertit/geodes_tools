# GEODES-Tools Notebooks

[![GEODES-Tools](https://img.shields.io/badge/CNES-GEODES--Tools-0055A4?style=for-the-badge&logo=cnes&logoColor=white&labelColor=1E293B)](https://geodes-tools.cnes.fr/)
[![EOReader Docs](https://img.shields.io/badge/Docs-EOReader-0284C7?style=for-the-badge&logo=readthedocs&logoColor=white&labelColor=1E293B)](https://eoreader.readthedocs.io/stable/)
[![EOSets Docs](https://img.shields.io/badge/Docs-EOSets-0D9488?style=for-the-badge&logo=readthedocs&logoColor=white&labelColor=1E293B)](https://eosets.readthedocs.io/latest/)


A collection of tutorial Jupyter notebooks developed by [iCube-SERTIT](https://sertit.unistra.fr/) for the CNES [GEODES-Tools](https://geodes-tools.cnes.fr/) portal.

These notebooks show Earth Observation (EO) workflows powered by **[EOReader](https://eoreader.readthedocs.io/stable/)** and **[EOSets](https://eosets.readthedocs.io/latest/)**, alongside complementary open-source geospatial libraries from the EO ecosystem (**[EODAG](https://eodag.readthedocs.io/en/stable/)**, **[GeoUtils](https://geoutils.readthedocs.io/en/stable/)**, etc.).

---

## Available Notebooks

| Notebook | Description | Sensors / Data | Key Libraries | Launch |
| :--- | :--- | :--- | :--- | :---: |
| [`EOReader.ipynb`](notebooks/EOReader.ipynb) | **Getting started with EOReader & EOSets** — Multi-sensor burned area extraction over Saumos (Gironde, France) using `NBR`/`dNBR` and `MNDWI`, validated against Copernicus EMS Rapid Mapping ground truth (`EMSR899`), then streamlined with `EOSets`'s `Pair` object. | Sentinel-2 L2A, Landsat-9 L2SP (Planetary Computer) | `eoreader`, `eosets`, `geopandas`| [![Open In Colab](https://img.shields.io/badge/Open_in_Colab-1E293B?style=for-the-badge&logo=googlecolab&logoColor=F9AB00)](https://colab.research.google.com/github/sertit/geodes_tools/blob/main/notebooks/EOReader.ipynb) |
| [`LIS_workflow.ipynb`](notebooks/LIS_workflow.ipynb)<br> ⚠️ Work In Progress| **Snow Cover Mapping with Let-It-Snow (LIS) and EOReader** — Reproduction of the CNES Let-It-Snow algorithm over the Écrins massif (French Alps): two-pass snow detection (`NDSI`, `RED`, `MNDWI`, cloud mask), snowline elevation ($Z_s$) estimation from DEM, and Fractional Snow Cover (FSC). | Sentinel-2 L2A (Planetary Computer), Copernicus DEM GLO-30 (Earth Search) | `eodag`, `eoreader`, `eosets`, `geoutils` | [![Open In Colab](https://img.shields.io/badge/Open_in_Colab-1E293B?style=for-the-badge&logo=googlecolab&logoColor=F9AB00)](https://colab.research.google.com/github/sertit/geodes_tools/blob/main/notebooks/LIS_workflow.ipynb) |

---

## Getting Started

### Run on Google Colab (Recommended)

Click any **Open in Colab** badge in the table above. Each notebook includes a setup cell that automatically installs the required Python packages using `uv`.

### Run Locally with `uv`

1. Install [`uv`](https://docs.astral.sh/uv/getting-started/installation/) if you don't have it yet.
2. Clone the repository and create the virtual environment:

   ```bash
   git clone https://github.com/sertit/geodes_tools.git
   cd geodes_tools
   uv sync
   ```

3. Launch JupyterLab (or open the `.ipynb` files in VS Code / Cursor and select the `.venv` kernel):

   ```bash
   uv run jupyter lab
   ```

> **Note:** When running locally with `uv sync`, you can skip the first `!uv pip install ...` setup cell in each notebook. On Windows, using **WSL** (Linux) is recommended, as `eoreader` does not support remote DEM URLs natively on Windows.

---

## Resources

- **CNES GEODES Portal:** [geodes.cnes.fr](https://geodes.cnes.fr/)
- **CNES GEODES-Tools:** [geodes-tools.cnes.fr](https://geodes-tools.cnes.fr/)
- **EOReader Documentation:** [eoreader.readthedocs.io](https://eoreader.readthedocs.io/stable/)
- **EOSets Documentation:** [eosets.readthedocs.io](https://eosets.readthedocs.io/latest/)
- **EODAG Documentation:** [eodag.readthedocs.io](https://eodag.readthedocs.io/en/stable/)
- **Let-It-Snow (LIS) on GEODES-Tools:** [geodes-tools.cnes.fr/en/data/lis/lis.html](https://geodes-tools.cnes.fr/en/data/lis/lis.html)
- **iCube-SERTIT:** [sertit.unistra.fr](https://sertit.unistra.fr/)

---

## Credits

Developed by **[iCube-SERTIT](https://sertit.unistra.fr/)** for **[CNES GEODES-Tools](https://geodes-tools.cnes.fr/)**.

- Ground truth in `EOReader.ipynb` comes from [Copernicus Emergency Management Service — Rapid Mapping (EMSR899)](https://mapping.emergency.copernicus.eu/activations/EMSR899/aois/).
- The `LIS_workflow.ipynb` methodology is based on Gascoin, S., Grizonnet, M., Bouchet, M., Salgues, G., and Hagolle, O. (2019), *Theia Snow collection: high-resolution operational snow cover maps from Sentinel-2 and Landsat-8 data*, Earth Syst. Sci. Data, 11, 493–514, [doi:10.5194/essd-11-493-2019](https://doi.org/10.5194/essd-11-493-2019).
