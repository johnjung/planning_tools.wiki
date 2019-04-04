(work in progress)

![test](https://upload.wikimedia.org/wikipedia/commons/8/8b/Copyleft.svg)

# Why Clustering?

Clustering can show how items can be grouped together *in ways that make sense to your users*. For example, you might use clustering to help you figure out what section of a website a specific page belongs in. 

The following procedure works for two types of card sorts:

* **open**, where participants place items into whatever groups they like.
* **closed**, where participants place items into pre-selected groups. 

# Example: The Beer Flavor Wheel

We'll use a card sort of data from a beer flavor wheel as an example. I first saw one of these flavor wheels during a brewery tour at the [New Glarus Brewing Co.](https://newglarusbrewing.com) in Wisconsin. I learned that the wheel can be useful for off-flavor training, where brewers sensitize their palates to aid the quality control process. 

The first beer flavor wheel was developed by M.C. Meilgaard in the 1970's. I borrowed flavor descriptors from one of the alternate (and less technical) flavor wheels available online. Most of these diagrams are arranged in a circle, where flavors that are "neighbors" can be assumed to be similar. I was curious about what relationships might exist "across the wheel", when flavors aren't direct neighbors in the diagram.

To play with this question, I did three open card sorts of the flavors on the wheel. Data summarizing these tests is available as a [sample](https://github.com/johnjung/insight_matrix/blob/master/sample_data/beer_flavor_wheel.csv) in the insight_matrix package. The data is a CSV spreadsheet with three columns: the first column is a string that uniquely identifies the specific card sort that produced the data. In this data set there were three tests: they're labeled "A", "B", and "C". 

The second column is a string that uniquely identifies the group, within that specific test. These groups are all numbers, like "01", "02", "03", etc. At this point I should note: the code could handle it if the test names, and group names, are either abstract, like they are in this example, or descriptive. If the test participant said that they placed "hoppy flavors" in a group they called "hoppy", it would be perfectly fine to code it that way in the data. But whatever descriptor people might use doesn't change the way the clustering algorithm behaves, so in this case I stuck with abstract group names. 

Finally, the third column contains the individual items themselves. In my test I made sure to place every item into a group- however, the similarity measure would still work if you allowed participants to "throw out" items and not group them. For this algorithm to work, test participants should not create groups for "items that didn't fit into other groups"- it's better for those items to be omitted.

## Working with this data

First, get a similarity matrix from card sort data by calculating the [Jaccard index](https://en.wikipedia.org/wiki/Jaccard_index) of each pair of items:

```console
cat sample_data/beer_flavor_wheel.csv | card sort --to-matrix - > beer_flavor_wheel_matrix.csv
```

Take a look at the matrix that was produced by that command. The command only fills in the lower triangle of the matrix, since the output matrix is symmetrical. Now, let's do hierarchical clustering on that matrix to cluster similar elements together. One of the things we'll have to choose is a linkage method- because this code uses python's [SciPy](https://www.scipy.org) library, you can look up the different [linkage methods in SciPy documentation](https://docs.scipy.org/doc/scipy/reference/generated/scipy.cluster.hierarchy.linkage.html). 

Here's the command. For the first run, we'll just output the clusters to the console so they're easy to see:

```console
cat beer_flavor_wheel_matrix.csv | matrix cluster --linkage-method=complete --ascii -
```