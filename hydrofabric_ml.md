
<div align="center">

# HydrofabricML: Powering Next-Generation Hydraulic and Hydrological Modeling with ML

**Arash Modaresi Rad** + the **Lynker Spatial Team**  
_Lynker • September 2025_

[![Standard](https://img.shields.io/badge/Standard-OGC%20HY_Features-blue)](#background-river-channel-characteristics)
[![Cloud-Native](https://img.shields.io/badge/Cloud--Native-GeoParquet-informational)](#the-data-model)
[![GeoAI-Ready](https://img.shields.io/badge/GeoAI-Ready-brightgreen)](#the-impact-of-hydrofabricml)
[![MLOps](https://img.shields.io/badge/MLOps-Enabled-orange)](#a-solution-model-ready-hydraulic-information)
[![Modeling](https://img.shields.io/badge/Methodology-GNN%20%26%20Ensemble-purple)](#ml-model-architecture-and-training)

</div>

---

**Table of Contents**

- [Executive Narrative](#executive-narrative)
  - [Background: River Channel Characteristics](#background-river-channel-characteristics)
  - [The Problem: Gap in Modeling](#the-problem-gap-in-modeling)
  - [A Solution: Model Ready Hydraulic Information](#a-solution-model-ready-hydraulic-information)
  - [The Data Model](#the-data-model)
  - [The Impact of HydrofabricML](#the-impact-of-hydrofabricml)
  - [Call to Action](#call-to-action)

- [Technical Appendix](#technical-appendix)
  - [ML Model Architecture and Training](#ml-model-architecture-and-training)
  - [Feature Engineering and Importance Analysis](#feature-engineering-and-importance-analysis)
  - [Model Validation, Benchmarking, and Uncertainty Quantification (UQ)](#model-validation-benchmarking-and-uncertainty-quantification-uq)




- [Conclusion](#conclusion)


---

 
## Executive Narrative 
 
### Background:  River Channel Characteristics
 
River channel geomorphology and hydraulic properties are fundamental parameters in hydraulic and hydrologic modeling. These modeling efforts range from academic test cases to large-scale, operational forecasting systems deployed by government agencies like NOAA, USGS, and the EPA. Prominent examples include hydraulic models such as HEC-RAS and nationwide hydrological frameworks like the WRF-Hydro-based National Water Model (NWM), the USGS National Hydrologic Model (NHM), and various Flood Inundation Mapping (FIM) methods such as Height Above Nearest Drainage (HAND). A foundational component in many of these systems, whether for routing flows or estimating inundation, is the Manning's equation.

The effective application of this foundational equation hinges on the accurate characterization of several key hydraulic parameters: channel top width, depth, cross-sectional shape, energy slope, and roughness. Given its central role in flood mapping, an accurate estimation of its components is critical for modeling river conveyance and any hydrological/hydraulic modeling. Its applications extend beyond flood forecasting to include sediment transport analysis, river temperature modeling, aquatic habitat suitability assessments, and reservoir outflow modeling.
 
The computational framework for organizing these river channel characteristics is based on the **Hydrofabric** and the OGC WaterML 2.0 Part 3: Surface Hydrology Features (HY_Features) standard. HY_Features provides an internationally recognized conceptual model for describing hydrologic features and their relationships, ensuring data interoperability. HydrofabricML operationalizes this standard by focusing on four foundational entities:
 
- **Flowpath**: A one-dimensional linear feature representing a holistic catchment reach, topologically defined as an edge bounded by inflow and outflow nodes.
- **Flowline**: The fine-scale geometric primitive underlying a Flowpath, representing a segment of the river network with its own topological pointers and incremental drainage area.
- **Hydrographic Network**: The interconnected system of rivers, watercourses, lakes, and reservoirs.[10]
- **Incremental Area**: The polygonal catchment that contributes runoff directly to a corresponding Flowline, serving as a fundamental unit for spatial analysis and can form the larger catchments called divides.
 
This conceptual abstraction of physical features fosters a global consensus, highlighting the need for a modeling framework that can extract and deliver analysis-ready channel characteristics. Lynker- HydrofabricML fulfills this role, integrating the hydrofabric conceptual data model into a robust infrastructure designed for **Geo-AI** and the development of **machine learning models** of environmental systems to aid in research and operations.
 
---
 
### The Problem: Gap in Modeling
 
While disparate measurements from surveys and remote sensing provide high-fidelity representations of river channel characteristics, these observations are **spatially fragmented** and **lack comprehensive coverage**. The cost of expanding direct measurements to all river reaches is prohibitive, especially considering the dynamic nature of fluvial systems. Furthermore, standard digital elevation models (DEMs) cannot penetrate the water surface, failing to capture essential bathymetric data and leading to an underestimation of channel conveyance capacity. This **significant observational gap** creates an opportunity for **machine learning (ML) models** to infer these missing properties by learning the complex, multi-dimensional relationships between sparse, high-quality observations and ubiquitous geospatial covariates such as climate and land surface attributes.
 
Key sources of limited observations include:
 
- **HEC-RAS Models**: Cross-section surveys provide highly realistic channel geometry but are limited to surveyed locations, are labor-intensive to acquire, and may represent outdated channel conditions.

- **SWOT Mission**: The Surface Water and Ocean Topography (SWOT) mission and its precursor, HydroSWOT, provide invaluable measurements of water surface elevation, slope, and width. However, in-situ ADCP measurements for HydroSWOT are sparse, and the satellite's effective resolution (~100m) omits a majority of river reaches that are smaller in width.

- **Satellite Observations**: Products derived from missions like Landsat, Sentinel, and archives like SWORD offer extensive data on channel width but do not directly provide bathymetric properties such as depth.

Each of these valuable datasets possesses significant limitations and varying spatial scales. The hydrofabric HY_Features based standard, however, provides a **common language** to aggregate and represent these disparate data sources onto a unified hydrofabric network. This consolidation provides an **unprecedented opportunity** to leverage all available datasets simultaneously, creating a rich training collection for ML pipelines. HydrofabricML is designed as a substrate for this data fusion, enabling the development of advanced ML models.

However, most current ML applications in hydrology treat these models as **static, point-in-time artifacts**. They are typically trained once and deployed, without a systematic process to incorporate new observational data or account for the dynamic, ever-changing nature of river morphology. This approach means models are prone to performance degradation over time and cannot be consistently evaluated or improved upon a unified hydrographic standard. HydrofabricML establishes a framework for **continuous integration** of new data sources, facilitating the **automated retraining, validation, and versioning** essential for data-hungry ML models. This **MLOps approach** ensures that as new data becomes available, the models evolve, and improvements are **continuously deployed** into operational forecasts.
 
Literature has demonstrated that AI/ML methods can accurately model hydrological variables given an accurate and abundant training set, informed with a high quality set of predictors, representing a paradigm shift in the hydrological sciences. However, a **significant computational and expertise bottleneck** currently prevents the widespread use of these best-in-class models. Largely, this is due to the lack of a comprehensive pipeline for generating the set of climate and environmental attributes that are inputs to the models. Researchers and practitioners face a daunting problem before modeling can even begin, users are required to manually gather, process, re-project, and re-format a heterogenous mix of geospatial hydrofabric data, meteorological forcings, and land surface geoattributes. This is not only extremely time consuming, but it also requires expertise in geospatial data science and computational engineering that effectively **locks out the broader community** from using these state-of-the-science AI tools for other use cases or in other locations.
 
---
 
### A Solution: Model Ready Hydraulic Information
 
The **Lynker HydrofabricML** framework delivers four core elements: (1) a **standardized data model** for multi-modal data ingestion and aggregation, (2) a **robust MLOps framework** for continuous model integration and deployment (CI/CD), (3) an **operational, queryable dataset** of inferred river channel characteristics, and (4) a **suite of software tools and APIs** to access these data products.
 
HydrofabricML provides **end-to-end AI/ML hydrologic modeling** for watersheds across the United States. It automates the extraction of diverse environmental variables and their spatio-temporal aggregation onto a user-defined hydrofabric. This automation **removes a significant barrier** to entry and paves the path for the next generation of AI/ML hydrologic applications.
 
Ongoing missions like SWOT continuously provide new and improved data. HydrofabricML is architected to rapidly ingest these new collections, perform model retraining or fine-tuning, evaluate performance gains, and manage model versioning. This **agile MLOps approach** allows the system to **evolve and improve** as new observations become available.

HydrofabricML produces a comprehensive set of characteristics essential for Manning's equation, representing river conveyance at different spatial scales. It provides the capability to infer the missing bathymetry not captured by DEMs and harmonizes all ML-driven estimations to ensure physical consistency among related variables (e.g., inferred slope and bathymetry are used to inform the roughness estimation). The pairing of ML-generated channel characteristics with DEM-derived cross-sections of river banks and floodplains yields a **comprehensive 3D representation** of the river corridor. This 3D view is **synchronized and cross-walkable** with national hydrologic modeling efforts that adhere to the HY_Features data model.
 
The integration of **Machine Learning Operations (MLOps)** is central to HydrofabricML's design. This entails establishing automated data pipelines for feature engineering, version control for both data and models, and creating reproducible training workflows. By treating model development and deployment as a unified, automated process, HydrofabricML MLOps ensures that the system is **reliable, scalable, and continuously improving**, transforming static research models into **dynamic operational assets**.
 
---
 
### The Data Model 
 
**Lynker HydrofabricML** provides a **CI/CD ML pipeline** that is tailored to the need of the end user, providing the **flexibility** to represent river channel characteristics at various catchment size realizations generated for a desired hydrofabric through geoprocessing.  In the one-to-one topological relationship between an Incremental Area and its flowline, the individual computational unit for feature engineering can be defined at the incremental area or flowline level, with further granularity achieved by associating multiple cross-sections to each flowline.
 
Based on Manning's equation, the key attributes that HydrofabricML generates are:
 
- **Top-Width (TW)**: Reach-averaged channel top width associated with the 100% or 50% AEP discharge.
- **Depth (Y)**: Reach-averaged channel mean depth associated with the 100% or 50% AEP discharge.
- **Channel-Shape (r)**: A coefficient derived from at-a-station hydraulic geometry (AHG) relations, describing channel shape as prabola, associated with the 100% or 50% AEP.
- **Slope (So)**: Reach-averaged water surface slope.
- **Roughness (n)**: Reach-averaged channel Manning's roughness coefficient.
 
This framework also supports the modeling of **dynamic variables**. For instance, observations of water surface slope from missions like SWOT enable the modeling of seasonal variations in slope and roughness. By clustering these characteristics by season, HydrofabricML can capture dynamic processes such as changes in vegetation or the effects of soil freeze-thaw cycles on channel resistance.
 
The HydrofabricML pipeline generates auxiliary data in a **cloud-ready, interoperable, and curated for AI/ML** datalake, utilizing formats like GeoParquet. This provides a streamlined data model rooted in open standards and a concrete, operational dataset optimized for U.S. hydrological workflows. The use of network-aware features, combined with Graph Neural Networks (GNNs), creates a framework that is **agnostic to the specific hydrofabric resolution**. This allows model outputs to be aggregated or disaggregated to any desired scale, providing **unprecedented flexibility** for diverse modeling tasks.
 
---
 
### The Impact of HydrofabricML
 
**Lynker HydrofabricML** provides **more than a dataset; it is a GeoAI-ready platform**. It provides not only accurate and up-to-date inferences of river channel attributes but also a rich, curated collection of meteorological, climate, land surface, and anthropogenic properties at the incremental area level. This powerful combination of inferred and observed data **lowers the barrier** for the continuous development of novel hydrological AI/ML based models. Furthermore, it is designed as a **collaborative ecosystem**, enabling datasets from key partners like NOAA, CIROH, USGS, EPA, DOE, and USACE to be natively linked, while in turn allowing these partners to leverage the framework’s unique **ML-informed properties** in their own applications. Its **scalable granularity** ensures the same framework can support both hyper-local flood studies and continental-scale water budgets, **maintaining high precision across all modeling scales**.
 
**Lynker HydrofabricML**developed GNNs can leverage this structure to learn from the network's topology, allowing information to propagate through the river system. This leads to more **physically consistent predictions** (e.g., ensuring channel dimensions increase logically downstream) and **improved performance in data-sparse regions** by borrowing strength from connected, well-observed reaches. By capturing the self-similar (fractal) patterns inherent in river networks, GNNs provide a powerful tool to extend analysis to any modeling scale and region, effectively **bridging the significant gaps** in direct observations.
 
---
 
### Call to Action 
 
By adopting HydrofabricML, agencies and research partners gain access to a **comprehensive and consistent set of variables**, from ML-derived channel attributes to curated land surface and climate data. This framework **fosters interoperability, ensures modeling consistency, and promotes reproducible science** across the hydrology community. It represents a **foundational step** towards a more integrated, efficient, and intelligent national water modeling enterprise. We encourage collaboration with agencies and researchers to further enhance this platform and accelerate innovation in Geo-AI.
 
---
 
## Technical Appendix 
 
### ML Model Architecture and Training
 
River networks are inherently graphs, making them ideally suited for Graph Neural Networks (GNNs). The hydrofabric provides the computational substrate the nodes (incremental area) and edges (flowline) while HydrofabricML populates this graph with rich feature sets. The HydrofabricML framework employs a **poly-algorithmic strategy**, selecting and ensembling machine learning models best suited for the specific hydraulic variable and the nature of the available training data. This **hybrid approach** ensures optimal performance across a diverse range of prediction tasks, from point-based attribute inference to network-consistent parameter fields.
 
### Feature Engineering and Importance Analysis
 
A robust feature engineering pipeline transforms raw geospatial and time-series data into a rich set of predictors. This process involves spatio-temporal aggregation of diverse covariates including meteorological forcings, land surface characteristics, soil properties, and anthropogenic factors onto the hydrofabric's computational units. To enhance model interpretability and performance, a systematic feature importance and reduction workflow is implemented. This involves correlation analysis, embedding and transformation, and feature importance quantification. This process is crucial for understanding the underlying physical processes the model has learned.
 
### Model Validation, Benchmarking, and Uncertainty Quantification (UQ)
A **rigorous validation strategy** is central to the framework, ensuring that models **generalize effectively** to ungauged locations and are not merely memorizing the training data. This is achieved through a multi-faceted approach rooted in MLOps best practices and scientific standards and involves spatially explicit cross-validation, automated hyperparameter tuning, regularization, and use of independent test set.
 
To contextualize the performance of the HydrofabricML models, their outputs are **rigorously benchmarked** against established methods and state-of-the-art models from scientific literature. Where possible, predictions are directly compared to outputs from other recently published machine learning models (e.g., EPA's ML derived channel dimensions) by aligning the hydrographic networks and evaluating performance against the same independent validation datasets. This ensures that the framework's performance is not just evaluated in isolation but is **contextualized within the broader scientific landscape**.
 
**Communicating the confidence** associated with ML predictions is critical for operational use. HydrofabricML integrates UQ methods tailored to its different model architectures. A Monte Carlo approach is employed to generate robust prediction intervals. This method leverages the inherent stochasticity of ensemble learning, providing a non-parametric and robust estimate of model uncertainty.
 
### Conclusion
 
HydrofabricML addresses a **critical bottleneck** in modern hydrology by systematically closing the observational gap in river channel characteristics through a **novel GeoAI framework**. By fusing disparate in-situ and remote sensing data within an **MLOps paradigm**, it delivers a **continuously improving, three-dimensional representation** of the nation's river corridors along with its hydraulic properties. The strategic use of the OGC HY_Features standard ensures interoperability, while the application of advanced machine learning, particularly Tree based and Graph Neural Networks, enables physically consistent and scalable inference across the complex geometry of river networks. This approach moves beyond static data products to create a **dynamic, model-ready information system** that empowers the next generation of hydraulic and hydrological modeling.
 
**Lynker's HydrofabricML provides a scalable, continuously learning, and interoperable GeoAI solution for characterizing 3D river channels, fundamentally enhancing national water prediction capabilities.**

