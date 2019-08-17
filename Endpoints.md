## Endpoints

### Posts 

`/wp-json/sap/v1/posts`

| Get Paramaters | default value | options                                                                                   | required |
|----------------|---------------|-------------------------------------------------------------------------------------------|----------|
| per_page       | 10            | any integer                                                                               | no       |
| page_no        | 1             | any integer                                                                               | no       |
| orderby        | date          | [LINK](https://codex.wordpress.org/Class_Reference/WP_Query#Order_.26_Orderby_Parameters) | no       |
| order          | DESC          | [LINK](https://codex.wordpress.org/Class_Reference/WP_Query#Order_.26_Orderby_Parameters) | no       |
| thumb          | thumbnail     | [LINK](https://codex.wordpress.org/Post_Thumbnails#Thumbnail_Sizes)                       | no       |

`/wp-json/sap/v1/post/:ID`

where `ID` is the post id.

| Get Paramaters | default value | options                                                             | required |
|----------------|---------------|---------------------------------------------------------------------|----------|
| thumb          | thumbnail     | [LINK](https://codex.wordpress.org/Post_Thumbnails#Thumbnail_Sizes) | no       |
| format         | html          | html, text                                                          | no       |

### Categories

`/wp-json/sap/v1/categories`

| Get Paramaters | default value | options | required |
|----------------|---------------|---------|----------|
| orderby        | name          | unknown | no       |
| order          | ASC           | unknown | no       |

`/wp-json/sap/v1/categories/hierarchical`

| Get Paramaters | default value | options | required |
|----------------|---------------|---------|----------|
| orderby        | name          | unknown | no       |
| order          | ASC           | unknown | no       |

### Author Data

`/wp-json/sap/v1/author/:ID`

where `ID` is the id of the author.