```json
{
	"table":"temp_tbl",
	"where":{
		"guid": {"VALUE":"seleccontrols","OP":"EQ"},
		"id>1": "RAW",
		"AND": {
			"blocked": "false",
			"created_on": ["func:now()", "GT"]
		}
	},
	"join": [
		{"query": "", "condition": "", "as": "", "type": "LEFT"}
	],
	"groupby": {"group": "category","having": "count(*)>1"},
	"orderby": ["id", "desc"],
	"limits": {"limit": 100,"offset": 0},
	"limit":10
}
```