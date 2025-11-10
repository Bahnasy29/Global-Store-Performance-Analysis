# Global Store Dataset Analysis

A comprehensive data analysis project examining global retail operations across 147 countries, focusing on sales performance, profitability, and strategic insights.

## 📊 Project Overview

This project analyzes a global store dataset to identify key business metrics, sales patterns, and opportunities for growth. The analysis covers sales performance, profit margins, product categories, and regional distribution.

### Key Metrics
- **Total Sales**: $61,821,272.47
- **Total Profit**: $1,467,457.29
- **Countries Served**: 147
- **Analysis Focus**: Sales trends, profitability, and market optimization

## 🔧 Data Cleaning & Processing

### Issues Identified & Resolved
- **Column Type Corrections**: Fixed mistyped Order Date and Ship Date columns
- **Missing Data**: Removed Postal Code column (80% missing values)
- **ID Optimization**: Removed Row ID column, using Customer ID as primary identifier
- **Duplicate Handling**: Flagged duplicates rather than removing (valid business scenario)
- **Data Formatting**: Converted discount column from numbers to percentages
- **Customer Segmentation**: Implemented customer count section using GROUP BY with Power Pivot

### New Calculated Fields
- **Total Sales**: Sales × Quantity
- **Cost Column**: Product cost calculations
- **Profit Margin**: Profitability analysis per product/category

### Data Organization
- Sorted by Customer ID for alphabetical ordering
- Automated cleaning pipeline created in Power Query

## 📈 Key Findings

### Top Performing Countries (Sales)
1. United States
2. Australia
3. France
4. China
5. Mexico

### Top Performing Countries (Profit)
1. United States
2. China
3. India
4. United Kingdom
5. France

### Category Performance
- **Best Selling**: Technology
- **Second**: Furniture
- **Third**: Office Supplies

### Sub-Category Insights

#### Top Selling Sub-Categories
- **Technology**: Phones
- **Furniture**: Chairs
- **Office Supplies**: Storage

#### Most Profitable Sub-Categories
- **Technology**: Copiers
- **Furniture**: Bookcases
- **Office Supplies**: Appliances

*Note: Most profitable items differ from top sellers*

### Regional Analysis
**Top 3 Sales Markets**:
1. APAC
2. EU
3. US

**Highest Shipping Costs**: North Asia, Central Asia, Oceania

## 🏆 Top Products

### Most Profitable Products
1. Canon imageCLASS 2200 Advanced Copier
2. Cisco Smart Phone, Full Size
3. Motorola Smart Phone, Full Size
4. Hoover Stove, Red
5. Sauder Classic Bookcase, Traditional

### Highest Sales Products
1. Apple Smart Phone, Full Size
2. Cisco Smart Phone, Full Size
3. Motorola Smart Phone, Full Size
4. Nokia Smart Phone, Full Size
5. Canon imageCLASS 2200 Advanced Copier

## 💡 Strategic Recommendations

### Expansion Opportunities
- **Market Growth**: Expand operations in top-performing countries
- **Shipping Optimization**: Reduce shipping fees to North Asia, Central Asia, and Oceania to drive more orders

### Product Strategy
- **Focus Areas**: Increase investment in Copiers, Appliances, and Bookcases (highest profit margins)
- **Furniture Category**: Implement targeted discounts and marketing campaigns (currently least profitable)
- **High-Margin Items**: Some chair models show exceptional profit margins

### Customer Segmentation
- **Primary Focus**: Consumers (highest sales and profit contribution)
- **Growth Potential**: Corporate and Home Office segments need attention

## 🎯 Top 10 Products to Prioritize

1. Apple Smart Phone, Full Size
2. Cisco Smart Phone, Full Size
3. Motorola Smart Phone, Full Size
4. Nokia Smart Phone, Full Size
5. Canon imageCLASS 2200 Advanced Copier
6. Hon Executive Leather Armchair, Adjustable
7. Office Star Executive Leather Armchair, Adjustable
8. Harbour Creations Executive Leather Armchair, Adjustable
9. Samsung Smart Phone, Cordless
10. Nokia Smart Phone, with Caller ID

## 🛠️ Tools & Technologies

- **Microsoft Excel**: Initial data cleaning and exploration
- **Power Query**: Automated data transformation pipeline
- **Power Pivot**: Data modeling and customer analysis
- **Data Analysis**: Grouping, aggregation, and statistical analysis
