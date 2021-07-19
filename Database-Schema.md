## `projects`
| column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key |
| title | string(60) | |
| sub_title | string(135) | not null |
| story | text | |
| funding_goal | integer | |
| current_funding | integer | |
| project_image_url | string(2048) | |
| project_video_url | string(2048) | |
| campaign_duration | integer | |
| is_live | boolean | not null |
| user_id | integer | not null |
| category_id | integer | not null |
| sub_category_id | integer | |
| country_id | integer | not null |
| created_at | datetime | not null |

* `user_id` references `users` table
* `category_id` references `categories` table
* `sub_category_id` references `sub_categories` table
* `country_id` references `countries` table

## `categories`
| column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key |
| name | string(50) | |

## `sub_categories`
| column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key |
| name | string(50) | |
| category_id | integer | |

* `category_id` references `categories` table

## `countries`
| column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key |
| name | string(100) | not null |

## `countries_to_rewards`
| column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key |
| countryId (?? diagram says tagId ??) | integer | not null |
| rewardId | integer | not null |

* `countryId` references `countries` table
* `rewardId` references `rewards` table

## `websites`
| column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key |
| url | string(2048) | |
| user_id | integer | not null |

* `user_id` references `users` table

## `rewards`
| column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key |
| title | string(60) | not null |
| price | integer | not null |
| description | string(1000) | not null |
| estimated_delivery | date | not null |
| quantity | integer | not null |
| shipsTo | varchar | not null |
| projectId | integer | not null |

* `projectId` references `projects` table

## `backings`
| column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key |
| amount | integer | not null |
| userId | integer | not null |
| rewardId (?? diagram says rewardsId >>) | integer | not null |
| projectId | integer | not null |

* `userId` references `users` table
* `rewardId` references `rewards` table
* `projectId` references `projects` table

## `users`
| column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key |
| username | varchar | not null |
| email | varchar | not null |
| hashedPassword | varchar (?? binary ??) | not null |
| firstName | varchar | not null |
| lastName | varchar | not null |
| biography | varchar | not null |
| createdAt | datetime | not null |
| updatedAt | datetime | not null |

## `paymentOptions`
| column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key |
| userId | integer | not null |
| ccNumber | integer | not null |
| ccv | integer | not null |
| expiration | date | not null |
| name | varchar | not null |
| zipcode | integer | not null |

* `userId` references `users` table

