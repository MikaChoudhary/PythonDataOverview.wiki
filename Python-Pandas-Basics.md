### Importing a CSV File
`import pandas as pd`

`import numpy as np`


df is the new identifier of your file

`df = pd.read_csv('pizza.csv')`


### Exporting CSV file out of Python 
df.to_csv('file.csv')


### Use certain Columns

`df = pd.read_csv('pizza.csv', usecols=['foo', 'what date did they join the bar'])`

Realize that df is changing now in what it means, it used to just be all the data, now df means these two columns only. Or you do this 

`df[['foo', 'what date did they join the bar']]`

`df.year`




### Exploring Data in a DataFrame
The first thing you probably want to do is see what the data looks like. Here a few ways to check out Pandas data.

`df.head() `    first five rows

`df.tail() `    last five rows

`df.sample(5)`  random sample of rows

`df.shape `     returns dimensionality of data frame

`df.describe()`   calculates measures of central tendency

`df.info()`       memory footprint and datatypes

`df.size `        returns the number of elements in DF 

`df.axes`        Returns the row axis labels and columns axis labels 

`df.index`  returns the index (label) and range of rows 

`df.columns` returns the names of the columns 



### Adding a New Column to a DataFrame
The quick and easy way is to just define a new column on the dataframe. This will give us column with the number 23 on every row. Usually, you will be setting the new column with an array or Series that matches the number of rows in the data.

`df['new_column'] = 23`
Need to build a new column based on values from other columns?

`full_price = (df.price + df.discount)`

`df['original_price'] = full_price`

Need the column in a certain order? The first argument is the position of the column. This will put the column at the begining of the DataFrame.

`df.insert(0, 'original_price', full_price)`

### Sorting a DataFrame by a Certain Column
Pretty self-explanatory, but very useful.

`df.sort_values('price', axis=0, ascending=False)`

### Apply a Function to Every Row in a Column
Anonymous lambda functions in Python are useful for these tasks. Let’s say we need to calculate taxes for every row in the DataFrame with a custom function. The pandas apply method allows us to pass a function that will run on every value in a column. In this example, we extract a new taxes feature by running a custom function on the price data.

`def calculate_taxes(price):`
    `taxes = price * 0.12`
    `return taxes`

### Select a Specific “Cell” Value
By cell I mean a single row/column intersection, like those in an Excel spreadsheet. You would expect this to be simple, but the syntax is not very obvious. There are three methods in Pandas that almost do the same thing, .loc, iloc, .ix – adding to the confusion for newcomers.

Typically, I use .ix because it allows a mix of integers and strings. Enter the index of the row first, then the column.

`df.ix[2, 'topping']` or `df.ix[4, 5]`

`df.iloc [0:4, : ]` returns top 4 rows, can also use bloc, loc, ix

### Filtering DataFrames with Conditional Logic
Let’s the we need to analyze orders that have pineapple in the topping column.

`filtered_data = df[df.topping == 'pineapple']`
Or that meet a certain price threshold

`filtered_data = df[df.price > 11.99 ]`

How about both at the same time? Just add the conditions to tuples and connect them with a bitwise operator.

`filtered_data = df[(df.price > 11.99) & (df.topping == 'Pineapple')]`

`== `Equals 
`!==` Not equals 
`< > =`Greater than or less than or equal to 





### Add a New Column with Conditional Logic
The where function in numpy is useful when extracting features with conditional logic. Let’s imagine the pizza parlor is only profitable on sales above $15.00. We create a new column based on this insight like so:

`df['profitable'] = np.where(df['price']>=15.00, True, False)`


### Finding the Mean or Standard Deviation of Multiple Columns or Rows
If you have a DataFrame with the same type of data in every column, possibly a time series with financial data, you may need to find the mean horizontally.

`df['mean'] = df.mean(axis=1)`
or to find the standard deviation vertically

`df.std(axis=0)`


### Combining DataFrames with Concatenation ['Rock' + 'Star' = 'Rock Star']
You can concatenate rows or columns together, the only requirement is that the shape is the same on corresponding axis. To concat rows vertically:

`pd.concat([df_1, df_2], axis=0)`

Or to concat columns horizontally:

`pd.concat([df_1, df_2], axis=1)`


### Combining DataFrames based on an Primary Key (Joins)
Merging in Pandas works just like SQL. If you you have two DataFrames that share a key, perhaps a pizza ‘order_id’, you can perform inner, outer, left, right joins just like you would in SQL.

`merged_df = df_1.merge(df_2, how='left', on='order_id')`

![](https://www.sitesbay.com/sql/images/join.png)


### Pivot Tables 

`pd.pivot_table(df, index = 'Year', columns = 'Period', values = 'SALES')`
`pd.pivot_table(df, index = 'Year', values = 'SALES', aggfunc=numpy.sum)`

###Converting Dates to their own Day, Week, Month, Year Columns
First, make sure the data is in datetime format. Then use dt method to extract the data you need.

`date = pd.to_datetime(df.date)`
`df['weekday'] = date.dt.weekday`
`df['year'] = date.dt.year`


### Nulls: Finding NaNs in a DataFrame
Count the total number of NaNs present:

`df.isnull().sum().sum()`

List the NaN count for each column:

`df.isnull().sum()`

Generates a boolean mask indicating missing values 
`df.isnull()`

Specific: Returns the columns and boolean values to show if the column has any null values or not 
`df.isnull().any()`



### Filling NaNs or Missing Data
Most machine learning algorithms do not like NaN values, so you’ll probably need to convert them. If the topping column is missing some values, we can fill them a default value.

`df.topping = df.topping.fillna('Cheese')`

or we can drop any row missing data across the entire DataFrame:

`df = df.dropna(axis=0)`




### Extracting Features by Grouping Columns
Grouping columns is a great way to extract features from data. This is especially useful when you have data that can be counted or quantified in some way. For example, you might have group pizzas by topping, then calculate the mean for price in each group. Multiple PizzaA sales, combine them all into one 

`df.groupby('topping')['discount'].apply(lambda x: np.mean(x))`
or maybe you want to see the count of a certain value

`df.groupby('topping')['discount'].apply(lambda x: x.count())`

`sum()`
`max()`
`min()`
`size()`
`count()`
`mean()`

`describe() ` generates descriptive statistics such as mean, std, count, etc 
`idxmax() ` retires the position of the maximum value


### Creating Bins
Let’s say we want to create 3 separate bins for different price ranges. This is especially useful for simplifying noisy data.

`bins = [0, 5, 15, 30]`
`names = ['Cheap', 'Normal', 'Expensive']`

`df['price_point'] = pd.cut(df.price, bins, labels=names)`


### Creating a new Column by Looping
Let’s say we want to categorize toppings by ‘vegetable’ or ‘meat’. Dealing with nominal values like these can be handled with a for loop. (Note: you can also use the apply function described earlier to perform this task. )

`topping_type = []`

`for row in df.topping:`
  `if row in ['pepperoni', 'chicken', 'anchovies']:`
     `topping_type.append('meat')`
   `else:`
     `topping_type.append('vegetable')`

`df['topping_type'] = topping_type`


### Loading Massive Datasets in Smaller Chunks
Sometimes you might have a massive file that will max out your RAM and crash your system. In that case, you might need to analyze the file in smaller chunks.

`chunksize = 500`
`chunks = []`
`for chunk in pd.read_csv('pizza.csv', chunksize=chunksize):`
    `# Do stuff...`
    `chunks.append(chunk)`

`df = pd.concat(chunks, axis=0)`


### Visualize 

boys = df[df.sex==='boy']
import matplotlib.pylab as plt 

x= boys[boys.name === 'Travis'].year 
y= boys[boys.name == 'Travis'].prop
plt.xlabel ('Year')
plt.ylabel ('Prop')
plt.title ('Travis')
plt.show()