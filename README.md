# Ichwan Daffa Dhiyaulhaq 🌍
**GIS Analyst | Python Developer | Geospatial Automation Specialist**

I bridge the gap between complex spatial data and operational efficiency through Python-driven automation. With a background as a GIS Analyst at SKK Migas, I specialize in building robust data governance frameworks and high-performance geoprocessing tools.

---

### 🚀 Featured Project: Geospatial Data Gatekeeper
*An Automated QA/QC Engine for Enterprise Spatial Databases*

* **The Challenge:** Manual verification of large-scale oil and gas spatial data was time-intensive and prone to critical human errors.
* **The Solution:** Developed a native ArcGIS Pro engine with a **4-Layer Validation Logic**:
    * **Layer 1:** Naming Convention (Regex-based standardization).
    * **Layer 2:** Geometry Integrity (Type & Topology validation).
    * **Layer 3:** Spatial Reference (CRS compliance check).
    * **Layer 4:** Attribute Schema (Mandatory fields & UWI integrity).
* **The Impact:**
    * **Performance:** Processed 5 test shapefiles in **0.11 seconds**.
    * **Scalability:** Engineered to handle **10,000+ records in ~3 seconds** using `arcpy.da.SearchCursor`.
    * **Actionable Insights:** Generates automated **CSV Audit Reports** for rapid data remediation.

👉 **[Explore the Code & Toolbox](https://github.com/idddaffa/geospatial-gatekeeper)**

---

### 🗺️ Featured Project: Area Automation Tool
*High-Precision Coordinate to Working Area (Polygon) Generator*

* **The Challenge:** Converting raw tabular coordinates into complex, topologically correct operational areas (polygons with donut holes) manually was tedious and prone to snapping errors or datum shifts.
* **The Solution:** Built a custom ArcPy tool featuring **Smart Topology Parsing**:
    * **Auto-Donut Polygons:** Automatically detects `INNER` boundaries and clips them from `OUTER` parent areas without manual editing.
    * **Micro-Precision:** Overrides default ArcGIS geoprocessing tolerances to maintain coordinate accuracy up to 12 decimal places (0.000000001 degrees).
    * **Automated Attribute Mapping:** Seamlessly extracts tabular data and injects it directly into the generated Feature Class Attribute Tables.
* **The Impact:** Eliminated manual digitizing workflows, guaranteeing 100% topological accuracy and preventing unintended geometry shifting for complex working areas.

👉 **[Explore the Code & Toolbox](https://github.com/idddaffa/area-automation)**

---

### 🛠️ Tech Stack
* **Languages:** Python (ArcPy, Pandas, NumPy), SQL.
* **Platforms:** ArcGIS Pro (Advanced Toolbox Dev), QGIS, GitHub for Version Control.
* **Domain:** Spatial Data Governance, Workflow Automation, Oil & Gas Data Management.

---

### 📈 Current Project: Renewable Energy
Currently developing a **Solar Power Plant (PLTS) Suitability Analysis** project. I am applying Multi-Criteria Decision Analysis (MCDA) to identify optimal sites in Indonesia (East Kalimantan/Sumba), aligning with global energy transition goals.

---

### 📫 Connect with Me
* **LinkedIn:** [linkedin.com/in/iddaffa](https://www.linkedin.com/in/iddaffa/)
* **Email:** [ichdhiyaulhaq@gmail.com](mailto:ichdhiyaulhaq@gmail.com)
