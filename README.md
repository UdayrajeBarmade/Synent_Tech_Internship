# Synent_Tech_Internship
Task 1: Data Cleaning & Preprocessing

Dataset: Titanic Dataset

Objective

Prepare raw data for analysis by handling inconsistencies, missing values, and formatting issues.

Methodology
1. Handling Missing Values
Identified missing data using .isnull()
Filled numerical columns (e.g., Age) using median
Filled categorical columns (e.g., Embarked) using mode
Dropped columns with excessive missing values (e.g., Cabin if required)
2. Removing Duplicates
Checked duplicate rows using .duplicated()
Removed duplicates to avoid bias in analysis
3. Data Type Conversion
Converted columns like Age to numeric
Converted categorical columns (Sex, Embarked) to category type
Ensured consistent formats for analysis
4. Renaming Columns
Standardized column names (lowercase, no spaces)
Improved readability and consistency
 Output

A clean dataset with:

No critical missing values
Consistent data types
Ready for analysis or modeling
 
 
 Task 2: Data Visualization

Dataset: Iris Dataset

 Objective

Visualize patterns and relationships between features.

 Methodology
1. Bar Chart
Compared average feature values across species
Identified differences in sepal length
2. Histogram
Analyzed distribution of petal length
Detected clustering patterns
3. Scatter Plot
Explored relationship between sepal and petal length
Used color encoding for species
4. Feature Comparison
Used pair plots to compare all features
Evaluated feature importance visually
 Visual Examples
Bar Chart
Histogram
Scatter Plot
Pair Plot
 Output
Clear visual separation of species
Identification of most important features (petal length & width)
Understanding of feature relationships
 
 
 Task 3: Exploratory Data Analysis (EDA)

Dataset: Netflix Dataset

 Objective

Identify trends, patterns, and insights in Netflix content data.

 Methodology
1. Summary Statistics
Used .info() and .describe()
Checked missing values and data distribution
2. Correlation Analysis
Converted duration to numeric
Generated correlation matrix
Evaluated relationships between numerical features
3. Trend Identification
Extracted year and month from date_added
Analyzed content growth over time
Studied seasonal content addition
4. Categorical Analysis
Analyzed distribution of content types (Movies vs TV Shows)
Identified top countries and genres
Visual Examples
Content Distribution
Yearly Trend
Top Genres
Correlation Heatmap
 Output
Identified growth trend after 2015
Recognized dominant content types and genres
Observed global content distribution (USA, India)
Found weak correlation among numerical features
