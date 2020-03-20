Technical Details of Recommendation to Enter the Short-Term Rental Market

I recommend that Watershed…[invests the $500,000.00 set aside as Short Term Rental Working Capital in the conversion of 16 selected properties in Miami, FL and Austin, TX. Two cities were selected as Short-Term-Rental cost and pull factor depends on the local environment such as how much municipalities will tax this activity, the attractiveness of the city, the demand for this service as well as the maturity of the market. These two cities had the greatest number of profitable properties in the first screening by Net Profits in the First Year After Conversion and meet Watershed’s key selection criteria of being Cash Flow Positive in the first year of conversion and thereafter, with a model created using the assumptions in Table 1. The two city strategy offers Watershed an opportunity to test the waters in two markets one in a mature market, Miami, FL where there is a Short Term Rental is flourishing and another in Austin, TX where Watershed can create a niche market as the Short Term Rentals have not yet been developed there. ]

The analysis that serves as the basis of my recommendation indicates that Watershed and its client would benefit from $___[4,096,500.22]___ of increased profits during the first year, and yearly profits of $___[36,165,500.22]___ every year thereafter if my recommendation is enacted. The initial capital investment needed to implement my recommendation would be $___[480,000.00]___.  This analysis is based on financial assumptions that were confirmed by company and industry experts, but sensitivity analyses indicate that Watershed should enter the short-term rental market with their client, even if these initial assumptions need to be revised. Below, I describe the analyses I used to arrive at my conclusion and report the results of my sensitivity analysis that assesses how expected profits and needed capital expenditure would change if my assumptions are modified.



Analysis Summary

I modeled the relationship between nightly rental price and occupancy rate for short-term rental properties using data from current short-term rentals managed by other companies and owners. I used this model to predict the short-term rental price that would maximize profits from each of Watershed’s client’s properties if it were managed as a short-term rental property. The metrics I report are based on the sum of the forecasted profits that would be gained and the forecasted capital investment that would be needed if my recommendation is followed, after the following are taken into account: (1) initial furnishing costs, (2) upkeep costs, (3) internet service fees, (4) regulatory fees, (5) hospitality charges (including key service and cleaning), (6) typical duration of stay, and (7) utilities. The details of the assumptions I used are provided below (Table 1), followed by a description of the results of my sensitivity analysis.

Analysis Assumptions and Sensitivity Analysis Ranges

Table 1

Consideration	Assumed Value	Source of Original Assumed Value	Minimum Value Tested
[(x - 0.125x]	Maximum Value Tested
[x + 0.125x]	Rationale for Range of Values Tested


[uncertainty of Austin, TX market
As the short-term rental market is already established in Miami, FL the expected service charges should be as stands, but that of Austin Texas is uncertain. As I’ve selected 7 properties in Miami, FL and 9 Properties in Austin, TX and : I will set the uncertainty factor to a minimum of (7-9)/16 = -0.125 in within a range of (x-0.125x), in the worst case to (x+0.125x) in the best case.]
Additional profit needed for a property to be considered “more profitable as a short-term rental”	$6,000	Watershed Financial Department	$5,625	$6,750.00	
Cost to convert property to short-term rental (includes furnishing and decorating)	$30,000	Watershed Marketing Department	$26,250	$33,750.00	
Years to depreciate capital expenditures	5	Watershed Financial Department	4.375	5.625	
Yearly upkeep	$6,000	Watershed Marketing Department	$5,250	$6,750.00	
Service fees to short-term stay website (e.g. Airbnb)	20%	Watershed Marketing Department	17.5%	22.5	
Regulatory fees (taxes and potential legal fees)	10%	Watershed Financial Department	8.75%	11.25%	
Hospitality charges (key service, cleaning, re-stocking)	$100	Watershed Financial Department	$87.50	$112.5	
Typical stay duration (days)	3	Watershed Marketing Department	2.625	3.375	
Monthly utilities per property	$300	Watershed Financial Department	$262.50	$337.5	



As agreed upon at the beginning of the project, some issues were NOT incorporated into the analysis, but could be incorporated in the future to help optimize short-term rental rates or to further refine projected profits (Table 2):

Table 2

Factor not included in analysis	Reason for exclusion from analysis
Weekly or seasonal changes in rental prices/occupancy rates	Instructions from Project Manager
Promotions, coupons, or special events	Instructions from Project Manager
Loss in rental income while property is converted	Instructions from Project Manager
Differences in utility rates across properties	Instructions from Watershed Financial Department


I have created a dashboard that illustrates the effects of changing these assumptions on predicted profits and required capital investment that is available to anybody on the team by request. The minimum additional profits Watershed could earn when the assumptions were modified within the ranges described above was $___[-414,010.44]___, if all the properties that are “more profitable” as a short-term rental are converted.  The maximum additional profits Watershed could earn when the assumptions were modified within the ranges described above was $___[414,010.44]___, if all the properties that are “more profitable” as a short-term rental are converted.  The modified set of parameters associated with this minimum and maximum value are provided below (Table 3). Overall, the parameter that affected profits most was ___________[Transaction Fees ]____________.


Table 3

Consideration	Value in Assumption Set that led to Minimum Profits
	Value in Assumption Set that led to Maximum Profits

Additional profit needed for a property to be considered “more profitable as a short-term rental”	$6,750.00	$5,625
Cost to convert property to short-term rental (includes furnishing and decorating)	$33,750.00	$26,250
Years to depreciate capital expenditures	5.625	4.375
Yearly upkeep	$6,750.00	$5,250
Service fees to short-term stay website (e.g. Airbnb)	22.5	17.5%
Regulatory fees (taxes and potential legal fees)	11.25%	8.75%
Hospitality charges (key service, cleaning, re-stocking)	$112.5	$87.50
Typical stay duration (days)	3.375	2.625
Monthly utilities	$337.5	$262.50


Predictive Modeling Details

I was provided with four types of information about short-term rentals of the same type (number of bedrooms, apartment or house, kitchen availability, unshared property) and in the same location as Watershed’s client’s 244 properties: a typical short-term nightly rental rate, the corresponding occupancy rate for the property with that rental rate, the 10th percentile nightly rental rate, and the 90th percentile nightly rental rate. When the typical rental prices were expressed in terms of percentiles relative to properties of the same type and in the same location—but not when they were analyzed as raw dollar values—they correlated linearly with occupancy rates:

I used the parameters of the regression line and Excel’s Solver optimization function to find the rental price and occupancy rate that would maximize the profits expected from each of Watershed’s client’s 244 properties. Any optimized price below the 10th percentile rate was replaced with the 10th percentile rate, and any optimized price above the 90th percentile rate was replaced with the 90th percentile rate, in order to account for lack of data outside of these ranges in the linear model. These optimized rental rates were entered into a financial cash flow and profit model that computed the expected revenue from each property based on its projected occupancy rate, and the expected costs according to the financial assumptions described above.

Linear Regression Line: 
y=-.79x+.85
R^2=.52


FOLLOW THESE STEPS:

To build the analytical dashboard in Tableau using the data models and assumptions you have discovered in prior weeks, see below!

--> Elicitation, by Face to face interviews
--> Data Extraction, with SQL
--> Model Creation, in Excel
--> Risk & Opportunity Analysis, in Excel
--> Model building, on Tableau
--> Sensitivity Analysis, in Tableau
--> Scenario Testing, on a Tableau Dashboard



Part of the CAPSTONE PROJECT submission, SKILLS USED: 
JOB READY: Data Analysis, Business Analysis, Business Analytics, Business Process,  Binary Classification, Microsoft Excel, Linear Regression, Tableau Software, Data Visualization (DataViz), Visualization (Computer Graphics),  MySQL, Teradata, SQL
