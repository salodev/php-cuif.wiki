## What resolves CUIF?
As their name tells Console User Interface Framework. Just user interface issues.
When you work with CUIF, you DO NOT have to link your application to your interface. Although you need a subclass of Application, it is a user interface application.
Your real application must be islated of your user interface implementation.
Tomorrow you may use WebOS for give to user an web accesible UI. So, when things are done well, make It becomes an easy task.

## Where I should put my code?
Well. You must make your application isolated. Build it with a Object Oriented Schema. If you already have an application, make at least classes with static methods such as a facade for your application, or like an abstraction layer.
Is a good practise put your application behind a webservice or a socket level service. I want to recommend it, because with CUIF you can write esaily an socket server, and `salodev` repo provides to you an abstraction class of socket.
