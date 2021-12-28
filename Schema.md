## Database Schema

### ```users```

| Column Name     | Data Type | Details                   |
|-----------------|-----------|---------------------------|
| ```id```              | integer   | not null, primary key     |
| ```username```        | string    | not null, indexed, unique |
| ```email```           | string    | not null, indexed, unique |
| ```session_token```   | string    | not null, indexed, unique |
| ```password_digest``` | string    | not null                  |
| ```created_at```      | datetime  | not null                  |
| ```updated_at```      | datetime  | not null                  |

* ```username```, unique: true, add_index
* ```email```, unique: true, add_index
* has_many: listings
* has_many: saves

***

### ```saves```

| Column name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| ```id```          | integer   | primary key, not null,         |
| ```user_id```     | integer   | foreign key, not null, indexed |
| ```listing_id```  | integer   | foreign key, not null, indexed |
| ```views```       | integer   | not null                       |
| ```note```        | string    | not null                       |
| ```created_at```  | datetime  | not null                       |
| ```updated_at```  | datetime  | not null                       |

* ```user_id```, references: ```users```, add_index
* ```listing_id```, references: ```listings```, add_index
* belongs_to: user
* belongs_to: listing

***

### ```listings```

| Column name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| ```id```          | integer   | primary key, not null,         |
| ```user_id```     | integer   | foreign key, not null, indexed |
| ```price```       | integer   | not null                       |
| ```state```       | string    | not null                       |
| ```city```        | string    | not null                       |
| ```zip_code```    | integer   | not null                       |
| ```address```     | string    | not null                       |
| ```est_payment``` | integer   | not null                       |
| ```created_at```  | datetime  | not null                       |
| ```updated_at```  | datetime  | not null                       |

* ```user_id```, references: ```users```, add_index
* belongs_to: user 

***

### ```overviews```

| Column name    | Data Type | Details                        |
|----------------|-----------|--------------------------------|
| ```id```             | integer   | primary key, not null,         |
| ```listing_id```     | integer   | foreign key, not null, indexed |
| ```time_on_dillow``` | integer   | not null                       |
| ```views```          | integer   | not null                       |
| ```saves```          | integer   | not null                       |
| ```description```    | string    | not null                       |
| ```created_at```     | datetime  | not null                       |
| ```updated_at```     | datetime  | not null                       |

* ```listing_id``` references: ```listings```, add_index
* ```views``` is an integer counting times listing page is visited
* ```saves``` is amount of ```users``` who have saved listing
* belongs_to: listing

***

### ```facts_and_features```

| Column name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| ```id```          | integer   | primary key, not null,         |
| ```listing_id```  | integer   | foreign key, not null, indexed |
| ```type```        | string    | not null                       |
| ```bedrooms```    | integer   | not null                       |
| ```bathrooms```   | integer   | not null                       |
| ```year_built```  | integer   | not null                       |
| ```heating```     | string    |                                |
| ```cooling```     | string    |                                |
| ```parking```     | string    | not null                       |
| ```lot```         | string    | not null                       |
| ```created_at```  | datetime  | not null                       |
| ```updated_at```  | datetime  | not null                       |

* ```listing_id``` references: ```listings```, add_index
* belongs_to: listing