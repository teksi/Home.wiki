# TEKSI Modules Releases

Every **Major** Release is based on the Long Term Release (LTR) of any software used (QGIS, PostgreSQL, postgis, ...)

**Minor** Releases and **Tech Preview** Releases are built to ensure the new functionalities integration (from modules and used softwares mentionned here above)

| Version      | Date       |Major / Minor |Based on QGIS version|Based on postgres version |Based on postgis version  |
|--------------|------------|--------------|-----------------|--------------------------|--------------------------|
| [2026.0](https://github.com/teksi/wastewater/milestone/11)       | 31.03.2026 (delayed to 11.7.26) | **Major**    | 3.44.8              |postgres 17               |postgis 3.5               |
| [2026.1 TWW](https://github.com/teksi/wastewater/milestone/13)/ [1.5 qwat](https://github.com/qwat/QWAT/milestone/17)       | 31.08.2026 (qwat delayed to 31.09.26)  | Minor        | 3.44.15             |postgres 17               |postgis 3.5               |
| [2027.0 TWW](https://github.com/teksi/wastewater/milestone/14)/ [1.6 qwat](https://github.com/qwat/QWAT/milestone/19)         | 30.11.2026 | Tech Preview | 4.4.0               |postgres 18               |postgis 3.6               |
|--------------|------------|--------------|-----------------|--------------------------|--------------------------|
| **2027.1**       | **31.03.2027** | **Major**    | **4.4.4**               |**postgres 18**               |**postgis 3.6**               |
| 2027.2       | 30.09.2027 | Minor        | 4.4.10              |postgres 18               |postgis 3.6               |
| 2028.0       | 30.11.2027 | Tech Preview | 4.8.4               |postgres 19               |postgis 3.7               |
|--------------|------------|--------------|-----------------|--------------------------|--------------------------|
|**2028.1**       | **31.03.2028** | **Major**    | **4.8.8**               |**postgres 19**               |**postgis 3.7**               |
| 2028.2       | 30.09.2028 | Minor        | 4.8.14              |postgres 19               |postgis 3.7               |
| 2029.0       | 30.11.2028 | Tech Preview | 4.12.4              |postgres 20               |postgis 3.8               |

⚠️ **postgres** version 14 will not be updated after end of 2026, please consider upgrading    
⚠️ **postgres** version 15 will not be updated after end of 2027, please consider upgrading

⚠️ The new Major and LTR Release of QGIS 4.4 is delayed: https://blog.qgis.org/2026/11/04/where-is-qgis-4.4.0/    

# TEKSI Modules Support Policy

The idea behind the TEKSI support policy is to encourage continuous update of modules to be able to deal with security updates, get new functionalities and fix bugs.

The TEKSI community does not bring any warranty to the supported modules but actively contributes to their testing and to assess their stability.

Fixes provided by the TEKSI community will always concern the LTR versions, the upcoming versions and the latest LTR (-1).

For QGIS this means in 2023 that tested versions are QGIS 3.22, 3.28, and current (3.30, 3.32, 3.24 (future LTR)).

We strongly recommend to work on **LTR releases** for production environments and to **update at least yearly the modules and their used softwares mentionned above**.

# TEKSI Functionnality Roadmap

See the roadmap in the roadmap table :
https://github.com/orgs/teksi/projects/2/views/4

# TEKSI Release Manager Guide

We want TEKSI modules to be technically as similar and simple as possible to avoid extra maintenance and high development costs. [This Guide](https://github.com/teksi/Home/wiki/TEKSI-Release-Manager-Guide) is meant to list mandatory elements to deal with release management of TEKSI modules.

# Roadmap archive

| Version      | Date       |Major / Minor |Based on QGIS version|Based on postgres version |Based on postgis version  |
|--------------|------------|--------------|---------------------|--------------------------|--------------------------|
| 2023.0       | 31.03.2023 | **Major**    | 3.28.4              |postgres 14               |postgis 3.2               |
| 2023.1       | 31.08.2023 | Minor        | 3.32.4              |postgres 14               |postgis 3.2               |
| 2023.2       | 30.11.2023 | Minor        | 3.34.4              |postgres 15               |postgis 3.2               |
|--------------|------------|--------------|---------------------|--------------------------|--------------------------|
| 2024.0       | 31.03.2024 | **Major**    | 3.34.8*             |postgres 15               |postgis 3.4               |
| 2024.1       | 31.08.2024 | Minor        | 3.38.4              |postgres 15               |postgis 3.4               |
| 2024.2       | 30.11.2024 | Minor        | 3.40.4              |postgres 16               |postgis 3.5               |
|--------------|------------|--------------|---------------------|--------------------------|--------------------------|
| 2025.0       | 31.03.2025 | **Major**    | 3.40.4              |postgres 16               |postgis 3.5               |
| 2025.1       | 31.08.2025 | Minor        | 3.40.8              |postgres 16               |postgis 3.5               |
| 2025.2       | 30.11.2025 | Minor        | 3.40.12             |postgres 17               |postgis 3.6               |
|--------------|------------|--------------|---------------------|--------------------------|--------------------------|

## known issues with various old versions

  
⚠️ **QGIS** [3.30] and newer break the digitize action for QGEP and TEKSI Wastewater!!!    
⚠️ **QGIS** [3.34.8](https://www.qgis.org/de/site/forusers/download.html#) fix digitize action and is required for TEKSI wastewater.    

⚠️ **postgres** version 12 will not be updated after end of 2024 and is no longer supported by TEKSI, please consider upgrading    
⚠️ **postgres** version 13 will not be updated after end of 2025, please consider upgrading    

⚠️🔥 **postgis** A bug was found and now fixed, **please upgrade** at least to the latest minor (3.2.7, 3.3.6, 3.4.2) 