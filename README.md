🍬 Nassau Candy DistributorFactory-to-Customer Shipping Route & Lead Time OptimizationAn end-to-end data analytics and predictive AI dashboard designed to diagnose logistics bottlenecks, optimize shipping routes, and evaluate scenario-based factory reallocations.📌 Executive SummaryNassau Candy Distributor manages a multi-factory supply chain supplying confectionery products across the United States. Long shipping distances and sub-optimal factory assignments directly impact shipping lead times, fuel consumption, and operational efficiency.This project analyzes 8,500+ orders and 10,000+ line items across origin factories and customer regions to:Analyze Historical Lead Times: Compute exact order-to-ship fulfillment timelines across shipping modes (Standard Class, Second Class, First Class, Same Day).Evaluate Reallocation Scenarios: Measure distance savings ($km$) and lead-time reductions ($days$) by reassigning product fulfillment to optimal alternative factories.Route Clustering (K-Means): Group supply chain routes by distance profiles and fulfillment velocity to detect regional bottlenecks.Predictive Lead-Time Modeling: Implement Machine Learning models (Random Forest, Gradient Boosting, Linear Regression) to accurately estimate shipment durations.🚀 Key Features🎛️ Interactive Streamlit Dashboard: Multi-tab layout featuring customizable filters for Factory Origins, Regions, Ship Modes, and Product Search.📍 Distance & Lead-Time Analytics: Visual breakdown of current baseline metrics versus alternative optimized scenarios using interactive Plotly charts.🗺️ US Geographic Mapping: Geographic visualizer highlighting order distributions and regional fulfillment pressure points.🤖 AI Reallocation Engine: Ranked decision center identifying high-impact product transfers with maximum distance and time savings.📊 Machine Learning Insights: Embedded model performance evaluation comparing algorithms on key metrics ($R^2$, $MAE$, $RMSE$).🛠️ Project Architecture & Workflow📁 Nassau_Candy_Streamlit/
│
├── 📜 app.py                            # Streamlit Multi-Tab Dashboard App
├── 📓 Nassau_Candy_Optimization.ipynb   # Complete Analysis, Clustering & ML Pipeline
├── 📊 Nassau Candy Distributor.xlsx     # Primary Business Dataset (Orders & Deliveries)
│
├── 📂 Generated Datasets/
│   ├── final_factory_recommendations.csv  # Reallocation Scenarios & AI Scores
│   ├── route_cluster_analysis.csv         # K-Means Route Segmentation Outputs
│   ├── ml_model_comparison.csv            # Machine Learning Performance Metrics
│   └── project_kpi_summary.csv            # High-level Executive Metrics Summary
│
├── 📜 requirements.txt                   # Project Dependencies
└── 📜 README.md                          # Documentation
📈 Methodology & Machine Learning Pipelinegraph TD
    A[Raw Order Data] --> B[Data Cleaning & Validation]
    B --> C[Haversine Distance & Lead Time Calculation]
    C --> D1[Scenario Reallocation Analysis]
    C --> D2[K-Means Route Clustering]
    C --> D3[ML Regression Pipelines]
    D1 --> E[Streamlit Interactive Dashboard]
    D2 --> E
    D3 --> E
1. Lead Time & Haversine Distance$$\text{Shipping Lead Time} = \text{Ship Date} - \text{Order Date}$$
Geographic factory-to-customer distance ($d$) is calculated using the spherical Haversine formula based on latitude/longitude pairs:
$$d = 2r \arcsin \left( \sqrt{\sin^2\left(\frac{\Delta \phi}{2}\right) + \cos(\phi_1)\cos(\phi_2)\sin^2\left(\frac{\Delta \lambda}{2}\right)} \right)$$2. Machine Learning RegressionModels trained to predict shipping durations across dynamic route attributes:Models Tested: Linear Regression, Random Forest Regressor, Gradient Boosting Regressor.Evaluation Metrics: Mean Absolute Error ($MAE$), Root Mean Squared Error ($RMSE$), and Coefficient of Determination ($R^2$).💻 Installation & Local SetupFollow these simple steps to run the Streamlit dashboard on your local system:1. PrerequisitesEnsure you have Python 3.10+ installed on your machine.2. Clone / Navigate to DirectoryOpen Command Prompt (CMD) or Terminal and navigate to the project folder:cd /d "%USERPROFILE%\Desktop\Nassau_Candy_Streamlit"
3. Install DependenciesInstall all required libraries using pip:py -m pip install -r requirements.txt
Alternatively, install main packages directly:py -m pip install streamlit pandas numpy plotly scikit-learn openpyxl
4. Launch Streamlit DashboardRun the dashboard application:py -m streamlit run app.py
The dashboard will open automatically in your browser at http://localhost:8501.📊 Dashboard Preview & ScreenshotsTabFocus AreaKey Features1. Overview & Trade-offsExecutive KPIs & ScattersDistance vs. Lead-Time scatter bubble chart & savings distribution.2. US Geography & Lead TimesRegional BottlenecksUS State map breakdown & historical fulfillment box plots across ship modes.3. Factory Reallocation EngineActionable OptimizationInteractive slider for distance reduction threshold & ranked factory swaps.4. Clusters, ML & Raw DataAI & Model EvaluationDetailed tables for K-Means route clusters and ML performance metrics.🤝 Key Recommendations & Business ImpactPrimary Bottlenecks: Standard Class shipments to distant Western regions show the highest delay vulnerability.Reallocation Potential: Reassigning high-volume SKUs to secondary regional hubs yields up to 40%+ average distance savings.Fulfillment Gains: Optimizing factory routing cuts down average fulfillment lead times by 1.5 to 2.3 days per shipment line item.Made with ❤️ for Nassau Candy Logistics Optimization
