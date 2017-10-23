To compare two different task forces use
```ruby
compare/tf1/tf2
```
at the end of the URL.

```ruby
http://api.techployee.com/boombeach/tf/compare/8vycqpju/8jr2uv0c
```

```json
status	200
statusMessage	"Task Force compared"
lastUpdated	"2017-10-16 03:27:26"
result	
date	"2017-10-16"
tfs	
0	
tag	"#8VYCQPJU"
name	"Angry Snacks"
family	"Angry"
forcePoints	33488
intel	107
size	25
players	25
operationStarted	418
operationSuccessRate	54
highestRank	3
highestForcePoints	36020
age	418
1	
tag	"#8JR2UV0C"
name	"Angry Lions"
family	"Angry"
forcePoints	32667
intel	159
size	25
players	25
operationStarted	420
operationSuccessRate	62
highestRank	7
highestForcePoints	33307
age	420
comparing	
forcePoints	"Angry Snacks (821)"
highestRank	"Angry Snacks (4)"
highestForcePoints	"Angry Snacks (2713)"
```

## Compare on a specific date

To compare two different task forces on a specific date use
```ruby
compare/tf1/tf2/date
```
at the end of the URL.

```ruby
http://api.techployee.com/boombeach/tf/compare/8vycqpju/8jr2uv0c/2017-10-15
```

```json
status	200
statusMessage	"Task Force compared"
lastUpdated	"2017-10-15 11:45:42"
result	
date	"2017-10-15"
tfs	
0	
tag	"#8VYCQPJU"
name	"Angry Snacks"
family	"Angry"
forcePoints	33554
intel	167
size	25
players	25
operationStarted	417
operationSuccessRate	54
highestRank	3
highestForcePoints	36020
age	417
1	
tag	"#8JR2UV0C"
name	"Angry Lions"
family	"Angry"
forcePoints	32656
intel	160
size	25
players	25
operationStarted	419
operationSuccessRate	62
highestRank	7
highestForcePoints	33307
age	419
comparing	
forcePoints	"Angry Snacks (898)"
highestRank	"Angry Snacks (4)"
highestForcePoints	"Angry Snacks (2713)"
```

