# Assignment-9
REST API USING Django
Created a basic 'welcome' API using Django REST Framework to understand how API responses work. Created model and registered it in the admin panel to manage data. Kept running and checking for error everystep to aqvoid error just like mentor in lecture video which reall helps. Then created a new python file serializers under 'welcome' app and wrote the code. Hence created POST APIs to send and store data in the database. Copied the code for pagination from 'https://www.django-rest-framework.org/api-guide/pagination/' and pasted in 'settings.py' file which created pages and all the posts created moved accordingly to pages. As part of module created authentication to restrict access and understand how login-based systems work in APIs.Was logged in thus loggede out first and then was able to check. Then added username field to posts so that each post entry is linked to it's specific user and applied permissions to control who can view or modify the data bfor which i had to create a new file 'permissions.py'. Then implemented filtering based on username to fetch the desired user content. During video learning and practise had already installed 'django_filters' thus didn't do it again and added it under 'installed app'section in 'settings'py' and then the rest of the coding. Applied date-based filtering to retrieve data based on time and also used ordering filters to sort the data (ascending/descending).

Learinings:
1)Understood how REST APIs are created using Django.
2)Learned basic operations using APIs.
3)Gained idea about authentication, permissions, and filtering.
4)Improved understanding of backend development concepts.
