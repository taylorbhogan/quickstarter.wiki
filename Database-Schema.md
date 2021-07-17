## `projects`
| column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key |
| name | varchar | not null |
| blurb | varchar | not null |
| story | varchar | not null |
| goal | integer | not null |
| toGoal | integer | not null |
| mediaShowcaseUrl | varchar | not null |
| campaignDuration | integer | not null |
| categoryId | integer | not null |
| subCategoryId | integer | not null |
| createdAt | datetime | not null |
| updatedAt | datetime | not null |

* `categoryId` references `categories` table
* `subCategoryId` references `subCategories` table

## `categories`
| column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key |
| name | varchar | not null |

## `subCategories`
| column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key |
| name | varchar | not null |
| categoryId | integer | not null |

* `categoryId` references `categories` table

## `rewards`
| column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key |
| name | varchar | not null |
| price | integer | not null |
| blurb | varchar | not null |
| quantity | integer | not null |
| delivDate | date | not null |
| shipsTo | varchar | not null |
| projectId | integer | not null |

* `projectId` references `projects` table

## `countries`
| column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key |
| name | varchar | not null |

## `countriesToProjectsAndOrRewards`
| column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key |
| countryId (?? diagram says tagId ??) | integer | not null |
| rewardId | integer | not null |

* `countryId` references `countries` table
* `rewardId` references `rewards` table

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