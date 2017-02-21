In structural php, when one logs in, one's credentials are stored in $_SESSION[]. in Yii2, we implement IdentityInterface, which is Yii2's own way of storing user data across sessions. If one's user roles were defined in the user table in this manner: 

user[user_id, username, password, user_role], 

the access level of a user can simply be acquired thus:
```php
$level = Yii::$app->user->identity->user_role;
```
Developers can then device if/else rules or whatever based on that variable. 

 
However, in largescale applications, user's login creds and their roles in the Web App often come in separate tables, which means you wouldn't be able to access the roles via $identity.


I found Yii2's method of defining user access levels a tad tedious, and so decided to do things the ol' $_SESSION way. Let's say we have a database with two tables: **user** and **access**, user being the table that holds each user's login credentials,  the access table defining each user's level of access. Like this:

user[user_id, username, password]; access[id, user_id, access_level]. 

I won't go through the mechanics of how login/logout works, but if you need to, feel free to go through the Yii2 docs first.

What we want to do is to store the user's access level in a session, named, say, **user.access_lv**. Upon user authentication, we will save it in said variable.
```php
class SiteController extends Controller(){
	public function actionLogin(){
	if(validated and logged in)
		// $level is the  access_level of the user, based on the db tables
		//the traditional method of setting a session variable
		$_SESSION['user.access_lv']=$level;
		//yii's method
		Yii::$app->session->set('user.access_lv',$level);
	}
}
```

having saved it in session, the variable can now be accessed globally thus:
```php
$accessLv = Yii::$app->session->get('user.access_level');
```

After that, one merely has to configure the behavior() of a controller in order to have rule based-access control working in their app. 

_HINT: matchCallback()_