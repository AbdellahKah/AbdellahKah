# Abdellah Kahlaoui

**Data Engineer · Business Intelligence**  /  Morocco

I build Python and SQL pipelines that help operations teams spot stalled parcels, track sales and plan training. I worked on logistics reporting at Speedaf Express, training management at OCP Group and industrial dashboards at Safran.

**[Logistics dashboard](https://abdellahkah.github.io/logistics-data-engineering-platform/demo/)** · **[Training dashboard](https://abdellahkah.github.io/enterprise-training-management-platform/demo/)** · [LinkedIn](https://www.linkedin.com/in/kahabdu1808) · [Email](mailto:kahlaouiabdellah6@gmail.com)

[![In a synthetic sample of 300 parcels, 78 were still open with no new scan for at least 48 hours. Open the logistics dashboard.](assets/parcel-monitor.svg)](https://abdellahkah.github.io/logistics-data-engineering-platform/demo/)

## Selected work

**[Logistics data pipeline](https://github.com/AbdellahKah/logistics-data-engineering-platform)** · Python, PostgreSQL, Docker  
Which parcels need a follow-up? I pull paginated records from a mock API, reconstruct each parcel’s latest status and separate inactivity from loss or damage. Eight SQL views expose current and historical metrics for BI reporting.  
[SQL views](https://github.com/AbdellahKah/logistics-data-engineering-platform/blob/main/sql/bi_views.sql) · [Power BI setup and DAX](https://github.com/AbdellahKah/logistics-data-engineering-platform/blob/main/docs/powerbi.md)

**[Training allocation platform](https://github.com/AbdellahKah/enterprise-training-management-platform)** · Django, React, TypeScript, SciPy  
Can we fill more seats without breaking eligibility and scheduling rules? I tested my allocation tool with 48 employees and 12 sessions. A greedy scheduler filled **110 of 120 seats**. A mixed-integer solver proved that was the maximum for this scenario.  
[Scheduling rules](https://github.com/AbdellahKah/enterprise-training-management-platform/blob/main/docs/allocation.md) · [Optimizer](https://github.com/AbdellahKah/enterprise-training-management-platform/blob/main/backend/training/optimizer.py)

*Both demos use synthetic data and are independent of my employers’ systems.*

## Applied mathematics

**[Can a routing model trained on 20 cities handle 100?](https://github.com/AbdellahKah/tsp-drl-pfe)**  
For my master’s research at FST Settat, I trained a PyTorch Pointer Network with three random seeds. On 100-city problems, nearest neighbour with 2-opt found shorter routes on average than the network’s best of 512 samples.  
[Results](https://github.com/AbdellahKah/tsp-drl-pfe/tree/main/artifacts/aggregation) · [Thesis in French](https://github.com/AbdellahKah/tsp-drl-pfe/blob/main/thesis/main.pdf) · Defense scheduled for January 2027

**Open to data engineering and BI roles** · Arabic, French and English
