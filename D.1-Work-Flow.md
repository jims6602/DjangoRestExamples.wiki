# Work Flow

## Step 1) Create The Model 
In the _**model.py**_ file you have to define a model object that gets sent back to the database.

`class ProfileFeedItem(models.Model):`  
    `"""Profile status update."""`  

    `user_profile = models.ForeignKey('UserProfile', on_delete=models.CASCADE)`  
    `status_text = models.CharField(max_length=255)`  
    `created_on = models.DateTimeField(auto_now_add=True)`  

    `def __str__(self):`  
        `"""Return the model as a string."""`  

        `return self.status_text`  
## Step 2) Create and run the mode migration  
After running the _**vagrant startup**_ and _**vagrant ssh**_ commands you build the tables in your database from your model.  

`(profiles_api) vagrant@ubuntu-xenial:/vagrant/src/profiles_project$ python manage.py makemigrations`  
`Migrations for 'profiles_api':`  
  `profiles_api/migrations/0002_profilefeeditem.py`  
    `- Create model ProfileFeedItem`  
`(profiles_api) vagrant@ubuntu-xenial:/vagrant/src/profiles_project$ python manage.py migrate`  
`Operations to perform:`  
  `Apply all migrations: admin, auth, authtoken, contenttypes, profiles_api, sessions`  
`Running migrations:`    
  `Applying profiles_api.0002_profilefeeditem... OK`  
`(profiles_api) vagrant@ubuntu-xenial:/vagrant/src/profiles_project$`  

## Step 3) Add the profile feed model to admin  
In the _**admin.py**_ file we register the new profile feed model with the admin   

`admin.site.register(models.ProfileFeedItem)`  

## Step 4) Creating a Serializer  
In the _**serializer.py**_ file you define serializer to convert JSON string object to python object  

`class ProfileFeedItemSerializer(serializers.ModelSerializer):`  
    `"""A serializer for profile feed items."""`  

    `class Meta:`  
        `model = models.ProfileFeedItem`  
        `fields = ('id', 'user_profile', 'status_text', 'create_on')`  
        `extra_kwargs = {'user_profile': {'read_only': True}}`  

## Step 4) Create a Viewset for our profile feed item  
(12.58. Create Viewset for our profile feed item)  

In the _**views.py**_ file you define how to handle creating, reading and updating profile feed items  

`class UserProfileFeedViewSet(viewsets.ModelViewSet):`  
    `"""Handles creating, reading and updating profile feed items."""`  

    `authentication_classes = (TokenAuthentication,)`  
    `serializer_class = serializers.ProfileFeedItemSerializer`  
    `queryset = models.ProfileFeedItem.objects.all()`  

    `def perform_create(self, serializer):`  
        `"""Sets the user profile to the logged in user."""`  

        `serializer.save(user_profile=self.request.user)`    

In the _**urls.py**_ file you register the viewset with the router  

`router.register('feed', views.UserProfileFeedViewSet)`  

## Step 5) Add permission for the feed API  
In the **_permission.py _** file allows the users can update their own profile  

`class PostOwnStatus(permissions.BasePermission):`  
    `"""Allow users to update their own profile."""`  

    `def has_object_permission(self, request, view, obj):`  
        `"""Check the user is trying to update their own status."""`  

        `if request.method in permissions.SAFE_METHODS:`  
            `return True`  

        `return obj.user_profile.id == request.user.id`  

In the UserProfileFeedViewSet class in the _**views.py**_ file we call the permission method 

`permission_classes = (permissions.PostOwnStatus, IsAuthenticatedOrReadOnly)`  

## Step 6) Test Profile Feed API  

First, we start our web server in the command line in the Vagrant virtual box.  

`(profiles_api) vagrant@ubuntu-xenial:/vagrant/src/profiles_project$ python manage.py runserver 0.0.0.0:8080` 

 Click on your API login. You use the ModHeader Chrome Plugin to assign the login token to this session.  
![login_get_authentication_token](https://github.com/jims6602/ImageForWiki/blob/main/profiles-rest-api/login_get_authentication_token.png)  

Click on your API Root Feed  
![Api Root Feed](https://github.com/jims6602/ImageForWiki/blob/main/profiles-rest-api/api_root_feed.png)




