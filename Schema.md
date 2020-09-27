# MongoDB Database Schema

## `User`
| Field name  | Data type | Details |
| ------------- | ------------- | ------------- |
| `_id`  | ObjectId | |
| `fullname`  | String  | required |
| `username`  | String  | required |
| `email`  | String  | required |
| `password`  | String  | required |
| `cover`  | Binary| default: null|
| `avatar`  | Binary| default: null|
| `birth_date`  | Date| required |
| `createdAt`  | Date| | 
| `updatedAt`  | Date| |


## `Tweet`
| Field name  | Data type | Details |
| ------------- | ------------- | ------------- |
| `_id`  | ObjectId | |
| `user`  | ObjectId| required, ref |
| `text`  | String  | required|
| `tweet`  | ObjectId| default: null, ref |
| `createdAt`  | Date| | 
| `updatedAt`  | Date| |


## `Like`
| Field name  | Data type | Details |
| ------------- | ------------- | ------------- |
| `_id`  | ObjectId | |
| `user`  | ObjectId| required, ref |
| `tweet`  | ObjectId| required, ref |
| `createdAt`  | Date| | 
| `updatedAt`  | Date| |