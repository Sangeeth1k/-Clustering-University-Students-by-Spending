Mini Project: Clustering University Students by Spending

1.Project Title

Clustering University Students by Spending Patterns using K-Means and Box Plot Analysis

2.Project Description

University students often have different spending habits depending on lifestyle, allowances, and financial backgrounds. By applying customer segmentation with K-Means clustering, we can group students into categories (e.g., “Budget-conscious”, “Balanced spenders”, “High spenders”) based on their survey responses. This helps understand financial behaviors and design better student financial programs.

Problem Statement

University students often show very different spending behaviors depending on lifestyle, background, and preferences. For example:

Some students spend mostly on academics and food.

Others spend more on entertainment and shopping.

By applying K-Means clustering, we can group students into distinct categories (clusters) based on their spending. This is useful for financial planning, targeted services, and behavioral understanding.

3.Objectives

To analyze university students’ spending habits using survey data.

To apply K-Means clustering for customer segmentation.

To visualize spending categories across clusters using Box Plots.

To interpret clusters and provide insights.

4.Dataset (Synthetic)

Since real survey data is not always available, we created a synthetic dataset of 200 students with 5 spending categories:

Food_Spending (monthly in ₹)

Transport_Spending (monthly in ₹)

Entertainment_Spending (monthly in ₹)

Academic_Spending (monthly in ₹)

Shopping_Spending (monthly in ₹)

Values are generated using normal distribution to mimic realistic spending.

5.Methodology

Step 1: Data Preparation

Generate synthetic dataset.

Ensure no negative values.

Store data in a DataFrame.

Step 2: Data Standardization

Spending values have different ranges.

Standardization (mean=0, std=1) ensures fair clustering.

Step 3: K-Means Clustering

Use Elbow Method to decide optimal number of clusters.

In our case, k=3 is chosen.

Assign each student a cluster label.

Step 4: Visualization

Use Box Plots to show distribution of spending across clusters.

Example: “High spenders” have larger medians in entertainment and shopping.

Step 5: Cluster Profiling

Calculate mean values per cluster.

Label clusters as:

Cluster 0 → Budget-conscious

Cluster 1 → Balanced spenders

Cluster 2 → High spenders

6.Results Elbow Method

The elbow curve showed that 3 clusters is an appropriate choice.

Box Plot Insights

Food Spending: One cluster spends consistently low, another moderate, and one high.

Entertainment Spending: Clear differences across clusters; high spenders allocate more to fun.

Shopping Spending: Differentiates high spenders strongly.

Cluster Summary (Example Output) Cluster Food Transport Entertainment Academic Shopping 0 Low Low Low Medium Low 1 Medium Medium Medium Medium Medium 2 High High High High High

7.Business / Real-world Application

University management: Identify students who need financial guidance.

Financial services: Offer budget management tools to specific segments.

Retailers & Cafeterias: Target promotions to “High spenders.”

Policy makers: Understand student financial stress points.

8.Conclusion

K-Means clustering successfully grouped students into 3 distinct categories.

Spending habits differ strongly in food, entertainment, and shopping categories.

Box plots provided clear visual evidence of spending behavior differences.

This approach can be extended with real survey data for better insights.
