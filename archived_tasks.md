```
N: Consolidate entries of the same day and tag
smsblog: H: graph, on add of entry redirect to graph (with correct tag/goal) [no more add link on graph page]
-: debug helper: able to set the current date to use b/c in development the test entries usually have dates in the past
but would need to factor any functions that use the now date [with TDD, abstracted the current date into the resource helper]
add entry test page, which allows for testing the short code array and other parsers at ADD [with TDD, this becomes obsolete]
bug: clicking on calendar cell doesn't open modal to create new entry [upgraded to full calendar 3.2.0]
Use route middleware for authentication
weight graph in d3, using hover and redraw on new params
filter out goals in one day
Calendar filter options; able to filter out fitness related (#fitness, @pull, @pups
[1] list of most common phrases. This would be most helpful for fitness. Not so much for everyday phrases. [I used a phrase counter and didn't find] 
mobile: button to refresh the graph;
2[maint] As admin, I want the system to detect duplicate entries on same day, or multiple weight tags on same day so the data is consistent. 
2[inform] As a user, I want to see how many entries contributed to averages so I can better understand the data
weight goal make a diet length forecasters.
Current weight-goal weight * 3500. 
Then divide by an estimated daily calorie difference for number of days. -: calculate weekly and monthly weight difference, but then multiply by 3500 to get calorie deficit and divide by interval
Simile view is not very useful, not going to implement to new blog
5[performance] As a user, I want to export/archive entries (?) format for Wordpress so that the All Entries loads faster; lower priority until see speed issue; Should I export entries over to the Blog Archive => the plan is not to focus on this until it becomes an issue in loading the FULL view!!
```