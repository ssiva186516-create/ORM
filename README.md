# Ex02 Django ORM Web Application
## Date:27/11/2026
## AIM
To develop a Django application to store and retrieve food delivery restaurant data from a food delivery website/database such as Swiggy or Zomato using Object Relational Mapping (ORM).


## ENTITY RELATIONSHIP DIAGRAM



## DESIGN STEPS

### STEP 1:
Clone the problem from GitHub

### STEP 2:
Create a new app in Django project

### STEP 3:
Enter the code for admin.py and models.py

### STEP 4:
Execute Django admin and create details for 10 books

## PROGRAM
'''
admin.py

from django.contrib import admin
from .models import Restaurant, RestaurantAdmin

admin.site.register(Restaurant, RestaurantAdmin)

models.py

from django.db import models
from django.contrib import admin

class Restaurant(models.Model):
    rid = models.IntegerField()
    rname = models.CharField(max_length=100)
    location = models.CharField(max_length=100)
    cuisine = models.CharField(max_length=100)
    rating = models.FloatField()

class RestaurantAdmin(admin.ModelAdmin):
    list_display = ('rid', 'rname', 'location', 'cuisine', 'rating')
'''    



## OUTPUT

![alt text](<Screenshot 2026-11-27 154516.png>)


## RESULT
Thus the program for creating E-commerce website database using ORM hass been executed successfully
