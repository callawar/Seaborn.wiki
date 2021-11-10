## **Seaborn Visualization Examples:**

**To view the names of all the builtin Seaborn datasets**

import searborn as sns<br>
import pandas as pd<br>
import matplotlib.pyplot as plt<br>
sns.get_dataset_names()<br>

**To load dataset "titanic"**

df = sns.load_dataset('titanic')

**To view the top 5 of the dataset**

tips.head()

**To get an "Count plot" bar chart to view where passengers came from**

sns.countplot(x='embark_town',data=df)

**To display "age" distribution as a plot**

sns.kdeplot(x = 'age', data = df, color = 'red')

**To display a distribution plot**

sns.displot(x='age',kde = True, bins = 5, data = df)


