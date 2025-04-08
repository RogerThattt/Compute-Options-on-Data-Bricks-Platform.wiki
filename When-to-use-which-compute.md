Welcome to the Compute-Options-on-Data-Bricks-Platform wiki!

<html>
<body>
<!--StartFragment--><div class="overflow-x-auto bg-no-repeat contain-inline-size">
Use Case | Recommended Compute Option | Reasoning
-- | -- | --
Exploratory Data Analysis | 🟢 Interactive Clusters | Ideal for running notebooks, interactive queries, and debugging. Clusters can auto-terminate to save costs.
ETL Pipelines (Batch Processing) | 🔵 Job Clusters | Job clusters are created per execution and terminated post-processing, reducing costs and ensuring performance.
Business Intelligence (BI) Queries | 🟠 Serverless SQL Warehouses | Fully managed, instantly scalable, optimized for SQL queries with cost-efficient pricing.
High-Performance SQL Processing | 🟣 Photon Engine | Vectorized query execution for significantly faster Delta Lake operations. Reduces cost by improving query speed.
Machine Learning / AI Model Training | 🟡 GPU Clusters | Uses NVIDIA GPUs for high-parallelism and faster model training. Recommended for deep learning workloads.
Big Data Processing at Low Cost | 🔴 Spot Instances | Utilizes spare cloud capacity for reduced pricing. Best for non-urgent workloads.
Long-Running, Stable Workloads | 🔵 Reserved Instances | Commitment-based pricing helps save costs for steady, high-volume workloads.
Data Governance & Security | 🟢 Unity Catalog Compute | Ensures fine-grained access control and multi-cloud data governance.

</div>
<p data-start="1718" data-end="1738" class=""><strong data-start="1718" data-end="1736">Key Takeaways:</strong></p>
<ul data-start="1739" data-end="2260">
<li data-start="1739" data-end="1802" class="">
<p data-start="1741" data-end="1802" class=""><strong data-start="1741" data-end="1769">Use Interactive Clusters</strong> for development and debugging.</p>
</li>
<li data-start="1803" data-end="1879" class="">
<p data-start="1805" data-end="1879" class=""><strong data-start="1805" data-end="1825">Use Job Clusters</strong> for ETL, batch processing, and scheduled workloads.</p>
</li>
<li data-start="1880" data-end="1946" class="">
<p data-start="1882" data-end="1946" class=""><strong data-start="1882" data-end="1915">Use Serverless SQL Warehouses</strong> for ad-hoc BI and reporting.</p>
</li>
<li data-start="1947" data-end="2007" class="">
<p data-start="1949" data-end="2007" class=""><strong data-start="1949" data-end="1970">Use Photon Engine</strong> for high-speed Delta Lake queries.</p>
</li>
<li data-start="2008" data-end="2058" class="">
<p data-start="2010" data-end="2058" class=""><strong data-start="2010" data-end="2030">Use GPU Clusters</strong> for AI and deep learning.</p>
</li>
<li data-start="2059" data-end="2122" class="">
<p data-start="2061" data-end="2122" class=""><strong data-start="2061" data-end="2083">Use Spot Instances</strong> for cost savings on non-urgent jobs.</p>
</li>
<li data-start="2123" data-end="2194" class="">
<p data-start="2125" data-end="2194" class=""><strong data-start="2125" data-end="2151">Use Reserved Instances</strong> for predictable workloads to save costs.</p>
</li>
<li data-start="2195" data-end="2260" class="">
<p data-start="2197" data-end="2260" class=""><strong data-start="2197" data-end="2226">Use Unity Catalog Compute</strong> for data security &amp; governance.</p></li></ul><!--EndFragment-->
</body>
</html>
