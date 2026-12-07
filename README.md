# EXNO-6-DS-DATA VISUALIZATION USING SEABORN LIBRARY

# Aim:
  To Perform Data Visualization using seaborn python library for the given datas.

# EXPLANATION:
Data visualization is the graphical representation of information and data. By using visual elements like charts, graphs, and maps, data visualization tools provide an accessible way to see and understand trends, outliers, and patterns in data.

# Algorithm:
STEP 1:Include the necessary Library.

STEP 2:Read the given Data.

STEP 3:Apply data visualization techniques to identify the patterns of the data.

STEP 4:Apply the various data visualization tools wherever necessary.

STEP 5:Include Necessary parameters in each functions.

# Coding and Output:

```
import seaborn as sns
import matplotlib.pyplot as plt
df=sns.load_dataset("tips")
df
```
<img width="757" height="540" alt="image" src="https://github.com/user-attachments/assets/7c5f40b7-d613-4deb-ac39-5660c93fd3ce" />

```
sns.lineplot(x="total_bill",y="tip",data=df,hue="sex",linestyle='solid',legend="auto")
```

<img width="791" height="603" alt="image" src="https://github.com/user-attachments/assets/170953b0-eb79-4c23-a636-03da2d4abc03" />


```
import seaborn as sns
import matplotlib.pyplot as plt
tips=sns.load_dataset("tips")
avg_total_bill=tips.groupby("day")["total_bill"].mean()
avg_tip=tips.groupby('day')["tip"].mean()
plt.figure(figsize=(8,6))
p1=plt.bar(avg_total_bill.index,avg_total_bill,label='Total Bill')
p2=plt.bar(avg_tip.index,avg_tip,bottom=avg_total_bill,label='Tip')
plt.xlabel('Day of the week')
plt.ylabel('Amount')
plt.title('Average Total Bill and Tip by Day')
plt.legend()
plt.show()
```


<img width="815" height="659" alt="image" src="https://github.com/user-attachments/assets/85d21188-de83-4a19-837f-395b6f9db915" />



```
avg_total_bill=tips.groupby("time")["total_bill"].mean()
avg_tip=tips.groupby("time")["tip"].mean()
p1=plt.bar(avg_total_bill.index,avg_total_bill,label='Total Bill',width=0.4)
p2=plt.bar(avg_tip.index,avg_tip,bottom=avg_total_bill,label='Tip',width=0.4)
plt.xlabel('Time of Day')
plt.ylabel('Amount')
plt.title('Average Total Bill and Tip by Time of Day')
plt.legend()
plt.show()
```

<img width="805" height="607" alt="image" src="https://github.com/user-attachments/assets/d9d4b049-fb2e-46cb-ad4a-6398104a6f11" />



```
import seaborn as sns
df=sns.load_dataset("tips")
sns.barplot(x="day",y="total_bill",hue="sex",data=df,palette="Set1")
plt.xlabel('Day of the Week')
plt.ylabel('Total Bill')
plt.title('Average Total Bill by Day and Gender')
plt.show()
```


<img width="840" height="610" alt="image" src="https://github.com/user-attachments/assets/fb1bf3da-a596-4de3-82f1-aaa3faf17034" />



```
import seaborn as sns
tips=sns.load_dataset("tips")
sns.scatterplot(x="total_bill",y="tip",hue="sex",data=tips)
plt.xlabel('Total Bill')
plt.ylabel('Tip Amount')
plt.title('Relationship Plot of Total Bill vs. Tip Amount')
plt.show()
```

<img width="751" height="577" alt="image" src="https://github.com/user-attachments/assets/b6450b1e-785e-4489-abda-4b0011cd9c4c" />


```
sns.histplot(data=tips,x="total_bill",hue="smoker",kde=True,palette="Set1")
plt.xlabel('Total Bill')
plt.ylabel('Frequency')
plt.title('Distribution of Total Bill by Gender')
plt.show()
```
<img width="779" height="577" alt="image" src="https://github.com/user-attachments/assets/82dd3837-b266-4be7-859d-2a62001e1591" />

<img width="807" height="693" alt="image" src="https://github.com/user-attachments/assets/7fd44552-c96d-4670-9f2f-27bc0ebeec34" />



```
sns.boxplot(x="day", y="total_bill", hue="smoker", data=tips, linewidth=2, width=0.6, boxprops={"facecolor": "lightblue", "edgecolor": "darkblue"},
            whiskerprops={"color": "black", "linestyle": "--", "linewidth": 1.5}, capprops={"color": "black", "linestyle": "--", "linewidth": 1.5})
```

<img width="805" height="596" alt="image" src="https://github.com/user-attachments/assets/5901be5c-9f9a-4edc-a8f0-96a2898f6706" />


  ```
sns.violinplot(x="day", y="total_bill", hue="smoker", data=tips, linewidth=2, width=0.6, palette="Set3", inner="quartile")
plt.xlabel('Day of the Week')
plt.ylabel('Total Bill')
plt.title('Distribution of Total Bill by Day and Smoker Status')
plt.show()
```

<img width="795" height="594" alt="image" src="https://github.com/user-attachments/assets/e8487502-22ee-4586-a03e-266a777441aa" />



```
import seaborn as sns
sns.set(style ='whitegrid')
tip=sns.load_dataset("tips")
sns.violinplot(x='day',y='tip',data=tip,palette='Set3')
```

<img width="817" height="629" alt="image" src="https://github.com/user-attachments/assets/9f3d62be-e76a-48c2-ab64-c1e3ff2a2967" />


```
sns.kdeplot(data=tips,x='total_bill',hue='time',multiple='fill',linewidth=3,palette='Set2',alpha=0.8)
```


<img width="740" height="547" alt="image" src="https://github.com/user-attachments/assets/83049e56-fa01-4057-90e5-55e94a65e9df" />
<img width="574" height="473" alt="image" src="https://github.com/user-attachments/assets/97860558-1d64-41a8-8471-658263807d24" />

<img width="764" height="599" alt="image" src="https://github.com/user-attachments/assets/acf92890-c545-4b6b-b911-eeb124992e02" />

<img width="725" height="598" alt="image" src="https://github.com/user-attachments/assets/c1d7fd6d-81f2-4d85-81c7-56208c61f539" />

## Summary :
In this experiment, data visualization was successfully performed using the Seaborn library in Python. The built-in Tips dataset was used to analyze relationships and patterns among total bills, tip amounts, days, gender, meal time, and smoking status. Various visualization techniques, including line plots, bar plots, scatter plots, histograms, box plots, violin plots, and KDE plots, were implemented to compare categorical data, identify relationships, and understand data distributions. Seaborn provided effective and informative graphical representations of the dataset.

Important functions used:

1.sns.load_dataset() – Loads the built-in dataset for visualization.
2.sns.lineplot() – Displays changes and relationships between variables using a line graph.
3.sns.barplot() – Compares average values between different categories.
4.sns.scatterplot() – Identifies the relationship between two numerical variables.
5.sns.histplot() – Displays the frequency distribution of numerical data.
6.sns.boxplot() – Shows the median, quartiles and outliers in the dataset.
7.sns.violinplot() – Displays data distribution and density in violin-shaped plots.
8.sns.kdeplot() – Represents the probability density distribution of data.
9.sns.set() – Sets the overall appearance and style of the graphs.

# Result:
Data visualization was successfully performed using the Seaborn and Matplotlib libraries. Different types of plots were generated to analyze relationships, compare categories, understand data distributions, and identify patterns and outliers in the Tips dataset. Thus, the experiment was completed successfully.
