**# 🚗 Used Cars Price Prediction - Exploratory Data Analysis \& Data Cleaning**



**## 📌 Dataset Overview**



**This project focuses on analyzing a used cars dataset to understand its structure, identify data quality issues, clean the data, and create meaningful features for future Machine Learning models.**



**### Dataset Information**



**- \*\*Dataset Name:\*\* Used Cars Dataset**

**- \*\*Total Records:\*\* 4,009**

**- \*\*Total Features:\*\* 12**

**- \*\*Target Variable:\*\* `price`**



**### Features**



**| Feature | Description |**

**|---------|-------------|**

**| brand | Car manufacturer |**

**| model | Car model |**

**| model\_year | Manufacturing year |**

**| milage | Total distance driven by the vehicle |**

**| fuel\_type | Fuel used by the vehicle |**

**| engine | Engine specifications |**

**| transmission | Transmission type |**

**| ext\_col | Exterior color |**

**| int\_col | Interior color |**

**| accident | Accident history |**

**| clean\_title | Clean ownership title information |**

**| price | Selling price of the vehicle |**



**---**



**# 🔍 Exploratory Data Analysis (EDA)**



**The following analyses were performed:**



**- Explored dataset structure and dimensions.**

**- Identified numerical and categorical variables.**

**- Generated descriptive statistics.**

**- Checked missing values.**

**- Checked duplicate records.**

**- Analyzed unique values of categorical features.**

**- Visualized feature distributions.**

**- Detected outliers using boxplots.**



**---**



**# ⚠️ Data Quality Issues Identified**



**During the exploratory analysis, the following issues were identified:**



**### 1. Missing Values**



**The dataset contained missing values in:**



**- `fuel\_type`**

**- `accident`**

**- `clean\_title`**



**### 2. Incorrect Data Types**



**- `price` was stored as a string containing "$" and commas.**

**- `milage` was stored as text with non-numeric characters.**



**### 3. Outliers**



**Extreme values were found in:**



**- Vehicle price**

**- Vehicle mileage**



**### 4. Duplicate Records**



**No duplicate records were found in the dataset.**



**---**



**# 🛠 Data Cleaning Techniques Applied**



**The following preprocessing steps were performed:**



**### Missing Value Handling**



**- Filled missing values in \*\*fuel\_type\*\* using the mode.**

**- Filled missing values in \*\*accident\*\* with \*\*"Unknown"\*\*.**

**- Filled missing values in \*\*clean\_title\*\* with \*\*"Unknown"\*\*.**



**### Data Type Conversion**



**Converted:**



**- `price` → Numeric**

**- `milage` → Numeric**



**### Duplicate Removal**



**- Checked for duplicate rows.**

**- No duplicates were present.**



**### Outlier Treatment**



**Outliers in:**



**- Price**

**- Mileage**



**were handled using the \*\*Interquartile Range (IQR)\*\* method.**



**---**



**# ⚙️ Feature Engineering**



**To improve future Machine Learning model performance, several new features were created.**



**### 1. Car Age**



**Calculated the age of the vehicle.**



**```**

**Car Age = Current Year - Model Year**

**```**



**---**



**### 2. Mileage Per Year**



**Calculated the average mileage driven each year.**



**```**

**Mileage Per Year = Mileage / (Car Age + 1)**

**```**



**---**



**### 3. Price Category**



**Vehicles were categorized into:**



**- Budget**

**- Mid-range**

**- Premium**

**- Luxury**



**based on their selling price.**



**---**



**### 4. Luxury Brand Indicator**



**Created a binary feature indicating whether a vehicle belongs to a luxury manufacturer.**



**Examples include:**



**- BMW**

**- Mercedes-Benz**

**- Audi**

**- Lexus**

**- Porsche**

**- Jaguar**



**---**



**### 5. Accident History Indicator**



**Created a binary variable indicating whether the vehicle has accident history.**



**- 0 = No accident**

**- 1 = Accident reported**



**---**



**### Bonus Feature**



**Created an \*\*Age Group\*\* feature:**



**- New**

**- Recent**

**- Old**

**- Very Old**



**---**



**# 📊 Five Key Insights**



**### Insight 1**



**The dataset contains \*\*4,009 used cars\*\* from a wide variety of manufacturers, making it suitable for predictive analysis.**



**---**



**### Insight 2**



**Luxury brands such as \*\*BMW, Mercedes-Benz, Audi, and Porsche\*\* generally have significantly higher selling prices than economy brands.**



**---**



**### Insight 3**



**Older vehicles tend to have higher mileage, indicating a strong relationship between vehicle age and total distance driven.**



**---**



**### Insight 4**



**The dataset contains missing values primarily in \*\*fuel type\*\*, \*\*accident history\*\*, and \*\*clean title\*\*, which required preprocessing before modeling.**



**---**



**### Insight 5**



**Price and mileage contain several extreme outliers, suggesting the presence of premium luxury vehicles and heavily used cars. These were handled using the IQR method to improve data quality.**



**---**



**# 💾 Output**



**The cleaned dataset was exported as:**



**```**

**used\_cars\_cleaned.csv**

**```**



**This dataset is ready for:**



**- Machine Learning**

**- Regression Models**

**- Price Prediction**

**- Feature Selection**

**- Model Evaluation**



**---**



**# 🛠 Technologies Used**



**- Python**

**- Pandas**

**- NumPy**

**- Matplotlib**

**- Jupyter Notebook**



**---**



**# 📁 Project Structure**



**```**

**Used\_Cars\_Project/**

**│**

**├── used\_cars.csv**

**├── used\_cars\_cleaned.csv**

**├── analysis.ipynb**

**├── README.md**

**└── requirements.txt**

**```**



**---**



**# ✅ Conclusion**



**This project successfully explored, cleaned, and transformed the used cars dataset by addressing data quality issues, engineering meaningful features, and preparing a clean dataset suitable for future Machine Learning models. The preprocessing steps improved the dataset's consistency and provided valuable insights into pricing patterns, vehicle characteristics, and data distributions.**

