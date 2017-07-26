## Lab #07-1 - Twitter Trending Analysis with D3plus

![](https://github.com/datarocksAmy/APL_WebCloud/blob/master/Lab%20Assignment/Lab07/Documentation/bubbleChart.png)<br><br>
 ( <a href="https://d3plus.org/examples/basic/b197f489fb0fc2093fee/"> Reference </a> )
> ### Twitter trending JSON file is streamed through Twitter API. I got the data through python and threw the file back to Web Storm for further visualization.
> ### Instead of using pure D3, I used a javascript library called D3plus to make the graph.
> ### Size of the bubble graph is based on the hashtag volume. The hashtag word is shown in the center of the circle if it can fit the size.

<br>

![](https://github.com/datarocksAmy/APL_WebCloud/blob/master/Lab%20Assignment/Lab07/Documentation/TreeMap.png)<br><br>
> ### An alternative plot - a treemap - is made with the same data source. In this graph, more trending hashtags can fit in the same graph than the first one.

<hr>

## Lab #07-2 - Seaboard Corp (SEB) Stock Price : Daily Price Changes in Heat Map + Average Stock Price by Month in Bar Chart

![](https://github.com/datarocksAmy/APL_WebCloud/blob/master/Lab%20Assignment/Lab07/Documentation/SEB%20Stock%20Price%202016%20Heat%20Map.png)<br><br>
 ( <a href="https://bl.ocks.org/mbostock/4063318"> Reference </a> )
 ( <a href="http://bl.ocks.org/KathyZ/c2d4694c953419e0509b"> Reference </a> )
> ## Daily Stock Price Change in % ( Heat Map Visualization ) :
> ### Historical stock prices for Seaboard Corp (SEB) are obtained from <a href="https://finance.yahoo.com/quote/seb?ltr=1"> Yahoo! Finance <a> in CSV form. The data is as of 01/01/2012 - 07/26/2017.
> ### Based on the opening, closing, adjusted prices of the stock on that day, along with the trading volume, we can get the daily price percentage change as of that week. The darker the blue, more positive increase on the price that day. The darker the red(orange-ish), the more on decreasing on the price.
> ### Notice on weekends or holidays the cell will be blank(white) since the market is closed. The rest of July doesn't have data yet so they're all blank as well. ( It's in the future!! )
> ### 

<hr>

![](https://github.com/datarocksAmy/APL_WebCloud/blob/master/Lab%20Assignment/Lab07/Documentation/SEB%20Average%20Stock%20Price%20by%20month%20Bar%20Chart.png)<br><br>
 ( <a href="https://bl.ocks.org/mbostock/3887051"> Reference </a> )
> ## Average Stock Price by Month from 2012-2017 July :
> ### Same source of historical stock prices (in this case only Adjusted Close) are used to calculate the average for each month.
> ### Bar chart is plotted by month for x-axis and average stock price for y-axis.
> ### Different colors represent year from 2012 to 2017.
> ### From the graph you can definitely see the company is growing rapidly and steadily in the past 5 years. I believe it will continue to grow!