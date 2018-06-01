# Database Schema

## Users

| Column        | Data Type     | Details       |  
| ------------- | ------------- | ------------- |
id | integer | not null, unique true, primary key
| username  | string  | not null, unique true |
email | string | not null, unique true
password_digest | string | not null, unique true
session_token | string | not null, unique true


## User profile

| Column        | Data Type     | Details       |  
| ------------- | ------------- | ------------- |
id | integer | not null, unique true, primary key
user id | integer | not null, unique true
description | string | 
avatar_url | string | default (blank profile image)

## Posts 
(can have many post medias)

| Column        | Data Type     | Details       |  
| ------------- | ------------- | ------------- |
id | integer | not null, unique true, primary key
title | string | optional
user_id | integer | not null
type | string | not null
description | string | 
image_url | string | 

## PostMedia 
(belongs_to post)

| Column        | Data Type     | Details       |  
| ------------- | ------------- | ------------- |
id | integer | not null, unique true, primary key
post_id | integer | not null
image_url | string | not null

## UserFollows

| Column        | Data Type     | Details       |  
| ------------- | ------------- | ------------- |
id | integer | not null, unique true, primary key
folling_id | integer | not null, unique true
followed_id | integer | not null, unique true

## Likes

| Column        | Data Type     | Details       |  
| ------------- | ------------- | ------------- |
id | integer | not null, unique true, primary key
user_id | integer | not null, unique true
post_id | integer | not null, unique true

## Reblogs

| Column        | Data Type     | Details       |  
| ------------- | ------------- | ------------- |
id | integer | not null, unique true, primary key
author_id | integer | not null, unique true
user_id | integer | not null, unique true
post_id | integer | not null, unique true
description | string |

## Collections

| Column        | Data Type     | Details       |  
| ------------- | ------------- | ------------- |
id | integer | not null, unique true, primary key
user_id | integer | not null, unique true
collection_name | string | not,null unique true in scope (user_id)
description | string | optional 

## Collection Posts

| Column        | Data Type     | Details       |  
| ------------- | ------------- | ------------- |
id | integer | not null, unique true, primary key
collection_id | integer | not null, unique true
post_id | integer | not null, unique true in scope (collection_id)


## tags

| Column        | Data Type     | Details       |  
| ------------- | ------------- | ------------- |
id | integer | not null, unique true, primary key
name | string | not null, unique


## taggings

| Column        | Data Type     | Details       |  
| ------------- | ------------- | ------------- |
id | integer | not null, primary key
tag_id | integer | not null, unique in scope (post_id), indexed, foreign key (references tags)
post_id | integer | not null, unique in scope (tag_id), indexed, foreign key (references posts)


