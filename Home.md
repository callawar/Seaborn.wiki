## **Seaborn Visualization Examples:**

**To view the names of all the builtin Seaborn datasets**

sns.get_dataset_names()

**To import the libraries**

import searborn as sns<br>
import pandas as pd<br>
import matplotlib.pyplot as plt<br>
sns.get_dataset_names()<br>

**To load dataset "titanic"**

df = sns.load_dataset('titanic')

**To view the top 5 of the dataset**

tips.head()

**To view data such as min, max, unique and count for a numerical value**

tips.describe()

**To get an "Count plot" bar chart to view where passengers came from**

sns.countplot(x='embark_town',data=df)

**To display "age" distribution as a plot**

sns.kdeplot(x = 'age', data = df, color = 'red')

**To display a distribution plot as Histogram (increase "bin" value to get a more accurate result)**

sns.distplot(tips['tip'],kde=False, bins=10);

**To display Kerner Density Estimate (KDE)**

sns.distplot(tips['tip'],hist=False, bins=10);

**To display a scatterplot**

sns.relplot(x="total_bill", y="tip", data=tips);

**To add a third variable with scatterplot with different colors**

sns.relplot(x="total_bill", y="tip", hue="smoker", data=tips);

**To display a lineplot**

sns.relplot(x="total_bill", y="tip", kind="line", data=tips)

**To separate the genders in the scatterplot**

sns.catplot(x="sex", y="tip", data=tips);

**To add a third variable for days of the week**

sns.catplot(x="day", y="total_bill", hue="sex", kind="swarm", data=tips);

**To sort on the x-axis**

sns.catplot(x="smoker", y="tip", order=["No", "Yes"], data=tips);








