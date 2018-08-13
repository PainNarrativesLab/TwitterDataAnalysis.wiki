# MySql databases

## Tables

### tweets

#### `tweets`.`tweetID` 


####  `tweets`.`userID`


#### `tweets`.`tweetText`, 


#### `tweets`.`favorite_count`, 


#### `tweets`.`source`, 


#### `tweets`.`retweeted`, 


#### `tweets`.`in_reply_to_screen_name`, 


#### `tweets`.`retweet_count`, 


#### `tweets`.`favorited`, 


#### `tweets`.`lang`, 


#### `tweets`.`created_at`, 


#### `tweets`.`updated`, 


#### `tweets`.`profile_background_tile`, 


#### `tweets`.`is_translation_enabled`, 


#### `tweets`.`profile_location`, 


#### `tweets`.`other_data`, 


#### `tweets`.`record_created`
- Timestamp
- Shows the date time at which the database record was created
- This is usually when the tweet was first captured by the miner


#### `tweets`.`record_updated`, 

- Timestamp
- Shows the date time at which the database record was created
- This is usually when the tweet was first captured by the miner



#### `tweets`.`audit_data`

-JSON
- Store for data which we use for auditing tweets

### users

### hashtags
    Notes
        - Not being populated by new version twitter miner

### tweetsXtags
    Notes
        - Not being populated by new version twitter miner



# Sqlite databases