## Task force details
To grab the details of your task force use the following 
```ruby
tag/2LLRYQPR
```
at the end of the URL.

```ruby
http://api.techployee.com/boombeach/tf/tag/2LLRYQPR
```

_Note that the hashtag symbol is not entered._

```json
status	200
statusMessage	"Task Force found"
lastUpdated	"2017-10-16 03:27:26"
result	
tag	"2LLRYQPR"
name	"Angry Turtles"
family	"Angry"
forcePoints	35744
intel	66
size	25
players	24
operationStarted	822
operationSuccessRate	58
highestRank	1
highestForcePoints	37731
age	822
```


## Task force details on a date
To get details on a specific date use

```ruby
tag/2LLRYQPR/date
```
```ruby
http://api.techployee.com/boombeach/tf/tag/2LLRYQPR/2017-10-15
```

_The date format is _yyyy-mm-dd__

```json
status	200
statusMessage	"Task Force found"
lastUpdated	"2017-10-15 05:14:55"
result	
tag	"2LLRYQPR"
name	"Angry Turtles"
family	"Angry"
forcePoints	35845
intel	180
size	25
players	22
operationStarted	820
operationSuccessRate	58
highestRank	1
highestForcePoints	37731
age	820
```



## Task force details between dates
To get details between a date ranges.
```ruby
tag/2LLRYQPR/fromdate/todate
```

```ruby
http://api.techployee.com/boombeach/tf/tag/2LLRYQPR/2017-10-14/2017-10-16
```

_The date format is _yyyy-mm-dd__

```json
status	200
statusMessage	"3 date range found"
lastUpdated	"2017-10-16 03:27:26"
result	
tag	"2LLRYQPR"
name	"Angry Turtles"
family	"Angry"
size	25
dates	
0	
2017-10-14	
forcePoints	35845
highestRank	1
highestForcePoints	37731
operationStarted	820
operationSuccessRate	58
1	
2017-10-15	
forcePoints	35709
highestRank	1
highestForcePoints	37731
operationStarted	821
operationSuccessRate	58
2	
2017-10-16	
forcePoints	35744
highestRank	1
highestForcePoints	37731
operationStarted	822
operationSuccessRate	58
```


