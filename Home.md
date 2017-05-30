
1.	var express = require('express');  
2.	var session = require('express-session');  
3.	var cookieParser = require('cookie-parser');  
4.	var app = express();  
5.	  
6.	app.use(cookieParser());  
7.	app.use(session({  
8.	    secret: '12345',  
9.	   name: 'testapp',   //这里的name值得是cookie的name，默认cookie的name是：connect.sid  
10.	    cookie: {maxAge: 80000 },  //设置maxAge是80000ms，即80s后session和相应的cookie失效过期  
11.	    resave: false,  
12.	    saveUninitialized: true,  
13.	}));  
14.	app.get('/awesome', function(req, res){  
15.	      
16.	    if(req.session.lastPage) {  
17.	        console.log('Last page was: ' + req.session.lastPage + ".");      
18.	    }      
19.	   req.session.lastPage = '/awesome'; //每一次访问时，session对象的lastPage会自动的保存或更新内存中的session中去。  
20.	    res.send("You're Awesome. And the session expired time is: " + req.session.cookie.maxAge);   
21.	});  
22.	  
23.	app.get('/radical', function(req, res){  
24.	    if (req.session.lastPage) {  
25.	        console.log('Last page was: ' + req.session.lastPage + ".");      
26.	    }  
27.	    req.session.lastPage = '/radical';    
28.	    res.send('What a radical visit! And the session expired time is: ' + req.session.cookie.maxAge);  
29.	});  
30.	  
31.	app.get('/tubular', function(req, res){  
32.	    if (req.session.lastPage){  
33.	        console.log("Last page was: " + req.session.lastPage + ".");      
34.	    }  
35.	  
36.	    req.session.lastPage = '/tubular';  
37.	    res.send('Are you a suffer? And the session expired time is: ' + req.session.cookie.maxAge);  
38.	});  
39.	app.listen(5000);   
