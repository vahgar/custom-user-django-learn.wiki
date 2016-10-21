Welcome to the custom-user-django-learn wiki!

This is in order to explain "How to use Custom Users in django".

First of all in your models.py file create a Custom User By extending django's AbstractBaseUser, We are using going to follow AbstractBaseUser in this one as I do not want to include username field in my model.

For Better understanding read AbstractBaseUser model from link below. (https://github.com/django/django/blob/master/django/contrib/auth/base_user.py)

Import the 3 things below in your models.py


    from django.contrib.auth.models import (
    BaseUserManager, AbstractBaseUser, PermissionsMixin
    )

Create your model as per requirement.

    class CustomUser(AbstractBaseUser, PermissionsMixin):

    email = models.EmailField(unique=True)
    first_name = models.CharField(max_length=30 )
    last_name = models.CharField(max_length=50, blank=True)
    is_staff = models.BooleanField(default=True)

We have Extended PermissionsMixin because it grants rights for user to Enter in default Admin Panel.

