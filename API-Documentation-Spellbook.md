# API Documentation Spellbook

## Create API
### url = http://localhost:8080/article
### method = POST

### Request :
| Parameter     | Desc                 | Type              | Example Value |
| ------------- |:--------------------:| -----------------:| -------------:|
| author        | author of article    | string (not null) | John Dew      |
| title         | title of article     | string (not null) | How to cook   |
| body          | body of article      | string (not null) | lorem ipsum   |

### Response :
| Parameter     | Desc                     | Type      | Example Value  |
| ------------- |:------------------------:| ---------:| --------------:|
| error_code	  | Error code of process    | String    | 0000   	      |
| error_message	| Error message of process | String    | success	      |

## Valid Flow

![1](https://user-images.githubusercontent.com/60681701/130218854-472cfa1f-5b58-474a-9b7e-40913a151525.PNG)

### Request 
```json
{
    "author": "John Dew",
    "title": "How to turn on wifi",
    "body": "lorem ipsum"
}
```

### Response
```json
{
	"error_code": "0000",
	"error_message": "success"
}
```

![1b](https://user-images.githubusercontent.com/60681701/130218870-a484dacf-9d1a-48a8-bda4-96264082069e.PNG)


## Invalid Flow - Author is null

![2](https://user-images.githubusercontent.com/60681701/130219087-5b557c2a-069a-421f-b87d-36a46dd63b6c.PNG)

### Request 
```json
{
    "author": "",
    "title": "How to cook a rock",
    "body": "lorem ipsum"
}
```

### Response
```json
{
	"error_code": "9999",
	"error_message": "article author cannot be null"
}
```

## Invalid Flow - Title is null
![3](https://user-images.githubusercontent.com/60681701/130219165-97e40ee2-4dc9-4593-9ece-a4039fb7d156.PNG)


### Request 
```json
{
    "author": "",
    "title": "How to cook a rock",
    "body": "lorem ipsum"
}
```

### Response
```json
{
	"error_code": "9999",
	"error_message": "article title cannot be null"
}
```

## Invalid Flow - Body is null
![4](https://user-images.githubusercontent.com/60681701/130219278-6bdafc5e-4ef1-4d4e-bea7-9cd0b0285a6d.PNG)

### Request 
```json
{
    "author": "John Dew",
    "title": "How to cook a rock",
    "body": ""
}
```

### Response
```json
{
	"error_code": "9999",
	"error_message": "article body cannot be null"
}
```


## Query API
### url = http://localhost:8080/article
### method = Get

### Request :
| Parameter     | Desc                 | Type    | Example Value |
| ------------- |:--------------------:| -------:| -------------:|
| author        | author of article    | string  | John Dew      |
| query         | query of article     | string  | How to cook   |

### Response :
| Parameter     | Desc                     | Type      | Example Value  |
| ------------- |:------------------------:| ---------:| --------------:|
| error_code	  | Error code of process    | String    | 0000   	      |
| error_message	| Error message of process | String    | success	      |
| list	        | Object of Article	       | []Article |	      	      |

### Article :
| Parameter     | Desc                 | Type     | Example Value              |
| ------------- |:--------------------:| --------:| --------------------------:|
| id            | id of article        | int      | John Dew                   |
| author        | author of article    | string   | John Dew                   |
| title         | title of article     | string   | How to cook                |
| body          | body of article      | string   | lorem ipsum                |
| created       | created of article   | datetime | 2021-08-20T09:59:23.59727Z |

### Valid Flow - Author + query
![3](https://user-images.githubusercontent.com/60681701/130220084-11733135-cc5b-4013-8ab8-315cc6680e85.PNG)


### Request 
```json
{
    "author": "Johnny",
    "query": "How to"
}
```

### Response
```json
{
	"error_code": "0000",
	"error_message": "success",
	"list_article": [{
		"id": 4,
		"author": "Johnny",
		"title": "How to sleep well",
		"body": "lorem ipsum",
		"created": "2021-08-20T09:59:23.59727Z"
	}]
}
```

### Valid Flow - query

![2](https://user-images.githubusercontent.com/60681701/130219821-f2a94685-838d-44ab-a79f-cd7a710892e0.PNG)

### Request 
```json
{
    "author": "",
    "query": "How to"
}
```


### Response
```json
{
	"error_code": "0000",
	"error_message": "success",
	"list_article": [{
		"id": 1,
		"author": "John Dew",
		"title": "How to cast a magic",
		"body": "lorem ipsum",
		"created": "2021-08-20T09:52:20.556695Z"
	}, {
		"id": 2,
		"author": "John Dew",
		"title": "How to cook a rock",
		"body": "lorem ipsum",
		"created": "2021-08-20T09:52:51.436214Z"
	}, 
  
  ...
  
  ]
}
```

### Valid Flow - author
![4](https://user-images.githubusercontent.com/60681701/130220143-52734bdb-f16c-4087-8c49-87fa6822bd5b.PNG)

### Request 
```json
{
    "author": "John Dew",
    "query": ""
}
```

### Response
```json
{
	"error_code": "0000",
	"error_message": "success",
	"list_article": [{
		"id": 1,
		"author": "John Dew",
		"title": "How to cast a magic",
		"body": "lorem ipsum",
		"created": "2021-08-20T09:52:20.556695Z"
	}, {
		"id": 2,
		"author": "John Dew",
		"title": "How to cook a rock",
		"body": "lorem ipsum",
		"created": "2021-08-20T09:52:51.436214Z"
	}, {
		"id": 3,
		"author": "John Dew",
		"title": "How to turn on wifi",
		"body": "lorem ipsum",
		"created": "2021-08-20T09:56:36.032203Z"
	}]
}
```