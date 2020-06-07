To install sugar upload the files and configure in `config/config.json`. For easy installation type it like this
`https://example.com/<sugar directory>/install.php`
follow the steps and done.
Config.json is still easy like the other method is just if you dont want to mess anything up dont delete `"thisbeforethe:":"ignore"`
Config.json example:
`
{
	"copyright":"BLUETHEFOX 2018",
	"version":"1.0.0",
	"dbusername":"databaseusername",
	"password":"database password",
	"dbhost":"localhost",
	"db":"database"
}
`

with the installer it will ask you to create tables in your database.


users table:
`
CREATE TABLE 'users' (
					'id' int(11) NOT NULL,
					'username' text NOT NULL,
					'email' text NOT NULL,
					'password' text NOT NULL,
					'user_type' text NOT NULL,
					'profile_picture' text NOT NULL
				  ) ENGINE=MyISAM DEFAULT CHARSET=latin1;
`
posts table:
`
CREATE TABLE 'posts' (
		'id' int(11) NOT NULL,
		'author' text NOT NULL,
		'posttimestamp' datetime NOT NULL,
		'type' text NOT NULL,
		'title' text NOT NULL,
		'description' text NOT NULL
	  ) ENGINE=MyISAM DEFAULT CHARSET=latin1;
`
the two tables required for sugar image board.