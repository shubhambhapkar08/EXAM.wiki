Welcome to the EXAM wiki!
MACHINE LEARNING
1. Create an HTML form that contain the Student Registration details and write a 
JavaScript to validate Studentfirst and last name asitshould not contain other than 
alphabets and age should be between 18 to 50.
ANS:
Student-form.html
<html>
<head>
<title style="color: blue;">Student Form</title>
</head>
<body>
<div id="error"></div>
<form id="form1" onsubmit="validation()">

Your First name: |  
-- | --
Enter Last name: |  
Enter age: |  
Enter mobile: |  
Enter Address : |  
Select Subject : | select subject BSC BSC(CS) BSC(CA)
 


</form>
<script src="Valid.js" type="text/javascript"></script>
</body>
</html>
Valid.js
7
function validation() { const fname = document.getElementById("fname")
const lname = document.getElementById("lname") const form =
document.getElementById("form1")const error1 = 
document.getElementById("error1") const mobile = 
document.getElementById("mobile") const address = 
document.getElementById("address") const email = 
document.getElementById("email") const pattern = /^[A-Z a-z]+$/; const mpatrn 
= /^([9]{1})-([0-9]{9})$/ const addpatrn = /^[A-Z a-z 0-
9]+$/ const emailpattern = /^[a-zA-Z0-9._-]+@ [ a-zA-Z0-9.-]+\.[a-zA-Z]
{2,4}$/ if (!pattern.test(fname.value))
{ alert("first name should contain alphabate only!!") return 
false
} if (!pattern.test(lname.value))
{ alert(“Last name should contain alphabates only”)
return false
} if(mobile.value.length != 10 )
{ alert(“Mobile number should be of ten number”)
return false
} if(addpatrn.test(address.value))
{ alert("Address does not contains special character") return 
false
}
if (!emailpattern.test(email.value))
{
alert("Enter the correct email address") return false
}
}
Output:
8
4. Create a Node.js file that will convert the output "Hello World!" into upper-case
letters.
Ans:
File.js
var http = require('http'); 
var uc = require('upper-case'); 
http.createServer(function (req, res) 
{
res.writeHead(200, {'Content-Type': 'text/html'});
/*Use our upper-case module to upper case a string:*/ 
res.write(uc.upperCase("Hello World!"));
res.end();
}).listen(8080);
Output:
9
5. Using nodejs create a web page to read two file names from user and append
contents of first file into second file.
Ans:
var fs = require('fs'); var file1 
='input.txt'; var file2 = 
'output.txt'; function
fileValidation()
{ fs.open(file1,'r',function(err,fd){ if(err)
{
return console.error(err);
} var buffer = new Buffer.alloc(30); 
fs.read(fd,buffer,0,buffer.length,0,function(err,bytes){
if(err) throw err; console.log(buffer.toString());
});
fs.appendFile(file2,buffer,function(err){ if(err) 
throw err; console.log("data saved 
!!!"); fs.close(fd,function(err)
{ if(err)
throw err;});
});
});
}
fileValidation();
Output:
10
6. Create a Node.js file that opens the requested file and returns the context to the 
client. If anything goes wrong, throw 404 error.
Ans:
var http = require('http'); 
var url = require('url'); 
var fs =require('fs'); 
http.createServer(function (req, res) {
var pathname = url.parse(req.url, true).pathname; console.log("Request for" 
+ pathname + "received."); 
fs.readFile(pathname.substr(1), function (err, data) 
{
if (err) {
console.log(err); 
res.writeHead(404, { 'content-type': 'text/html' });
res.end('<html><body><h1>404 Not found</h1></body></html>');
}
else {
res.writeHead(200, {
'content-type': 'text/html' });
res.write(data);
res.end();
}
});
}).listen(9030); 
console.log('server isrunning on port 8080');
index.html
<!DOCTYPE html>
<html>
<head>

<title>Sample Page</title>
</head>
<body>
Hello World! Welcome to web module.
</body>
</html>
11
Output:
12
7. Create a Node.js file that writes an HTML form, with an upload field.
Ans:
File.js
var http = require('http');
http.createServer(function (req, res) {
res.writeHead(200, {'Content-Type': 'text/html'});
res.write('<form action="fileupload" method="post"
enctype="multipart/formdata">');
res.write('<input type="file" name="filetoupload"><br>');
res.write('<input type="submit">'); res.write('</form>'); return 
res.end();
}).listen(8080);
Output:
13
8. Create a Node.js file that demonstrate create database and table in MySQL 
Ans:
Createdatabase.js
var mysql= require('mysql'); 
var con= mysql.createConnection({ 
host:"localhost",
user: "root",
password: "satara@123"
}); 
con.connect(function(err){
if (err) throw err; 
console.log("Connected!!");
con.query("create DATABASE mydb",
function(err,result){
if (err) throw err;
console.log("Database created");
});
});
Output:
14
9. write node is script to interact with the filesystem, and serve a web page from a
file.
Ans:
var http = require('http'); 
var url = require('url'); 
var fs =require('fs'); 
http.createServer(function (req, res) {
var pathname = url.parse(req.url, true).pathname; console.log("Request for" + 
pathname + "received."); 
fs.readFile(pathname.substr(1), function (err, data) {
if (err) {
console.log(err); 
res.writeHead(404, { 'content-type': 'text/html' });
res.end('<html><body><h1>404 Not found</h1></body></html>');
} else { 
res.writeHead(200, {'content-type': 'text/html' });
res.write(data);
res.end();
}
});
}).listen(9030); 
console.log('server is running on port 8080');
index.html
<!DOCTYPE html>
<html>
<head>
<meta charset="utf-8" />
<title>Sample Page</title>
</head>
<body>
Hello World! Welcome to web module.
</body>
</html>
15
Output:
16
10.Write node js script to build Your Own Node.js Module. Use require ('http')
module is a built-in Node module that invokes the functionality of the HTTP
library to create a local server. Also use the export statement to make functions
in your module available externally. Create a new text file to contain the functions
in your module called, "modules.js" and add this function to return today's date 
and time.
Ans:
var http = require('http'); var dateTime = require('node-datetime'); var dt = 
dateTime.create(); var formatted = dt.format('Y-m-d H:M:S'); 
http.createServer(function (req, res) { res.writeHead(200, {'Content- Type': 
'text/html'}); res.write("The date and time are currently: "
+formatted); res.end();
}).listen(8080);
Output:
17
11. Create a node js file named main.js for event-driven application. There should
be a main loop that listens for events, and then triggers a call back function when
one of those events is detected. 
Ans:
Main.js
// Import events module
var events = require('events');
// Create an eventEmitter object var eventEmitter 
= new events.EventEmitter();
// Create an event handler as follows var connectHandler 
= function connected() { console.log('connection
succesful.');
// Fire the data_received event 
eventEmitter.emit('data_received');
}
// Bind the connection event with the handler eventEmitter.on('connection', 
connectHandler);
// Bind the data_received event with the anonymous function 
eventEmitter.on('data_received', function() { console.log('data 
received succesfully.');
});
// Fire the connection event 
eventEmitter.emit('connection'); 
console.log("Program
Ended.");
Output:
18
12. Using node js create a User Login System
Ans.
 Index.html
<!DOCTYPE html>
<html lang = "en">
<head>
<meta charset = "UTF-8">
<title> My Form </title>
<style> 
#mylink{ fontsize: 25px; 
} 
</style>
</head>
<body align='center'>
<header>
<h1>Login</h1>
</header>
<form action="/login" method="POST">
<fieldset>
<label>Email ID</label>
<input type ="email" id = 'email' name="email"
placeholder="abc@example.com" required>
<br><br>
<label>Password</label>
<input type="password" id = "password" name="password" required>
<br><br>
<button type ="reset">Reset</button>
<button type ="submit">Submit</button>
</fieldset>
</form>
<br><br>
<a id="mylink" href="./registration.html">register</a>
</body>
</html
19
File.js
const express = require('express'); const
http = require('http'); const bcrypt = 
require('bcrypt'); const path = 
require("path"); const bodyParser = 
require('body
-parser'); const users = 
require('./data').userDB; 
const app = express(); const server
= http.createServer(app); 
app.use(bodyParser.urlencoded({extended:
false})); 
app.use(express.static(path.join(__dirname,'./')))
; 
app.get('/',(req,res) => { 
res.sendFile(path.join(__dirname,'./index.html')); })
; 
app.post('/register', async (req, res) => { try{ let foundUser
= users.find((data) => req.body.email === data.email); if (!
foundUser) { 
let hashPassword = await
bcrypt.hash(req.body.password, 10); 
let newUser = { 
id: Date.now(), username:
req.body.username, email:
req.body.email, password:
hashPassword, 
}; 
users.push(newUser); 
console.log('User list', users); 
res.send("<div align ='center'><h2>Registration
successful</h2></div><br><br><div align='center'><a
href='./login.html'>login</a></div><br><br><div 
align='center'><a href='./registration.html'>Register another 
user</a></div>"); 
} else { 
res.send("<div align ='center'><h2>Email already 
used</h2></div><br><br><div align='center'><a 
href='./registration.html'>Register again</a></div>"); 
} 
} catch{ 
res.send("Internal server error"); 
20
} 
}); app.post('/login', async (req, res) => { try{ let
foundUser = users.find((data) => req.body.email === data.email); if
(foundUser) {
let submittedPass = 
req.body.password; let storedPass = 
foundUser.password; 
const passwordMatch = await
bcrypt.compare(submittedPass, storedPass); if
(passwordMatch) { let usrname = foundUser.username; 
res.send(`<div align ='center'><h2>login 
successful</h2></div><br><br><br><div align ='center'><h3>Hello 
${usrname}</h3></div><br><br><div align='center'><a 
href='./login.html'>logout</a></div>`); 
} else { res.send("<div align 
='center'><h2>Invalid email or password</h2></div><br><br><div align 
='center'><a href='./login.html'>login again</a></div>"); 
} 
} else
{ 
let fakePass = `$2b$
$10$ifgfgfgfgfgfgfggfgfgfggggfgfgfga`; await
bcrypt.compare(req.body.password, fakePass); 
res.send("<div align ='center'><h2>Invalid email or 
password</h2></div><br><br><div align='center'><a 
href='./login.html'>login again<a><div>"); 
} 
} catch{ 
res.send("Internal server error"); 
} 
});
server.listen(3000, function(){ 
console.log("server is listening on port: 3000"); 
});
Output:
21
13. Create a node js file named main.js for event-driven application. There 
should be a main loop that listens for events, and then triggers a call back 
function when one of those events is detected. 
Ans:
Main.js
// Import events module
var events = require('events');
// Create an eventEmitter object var
eventEmitter = new events.EventEmitter();
// Create an event handler as follows var
connectHandler = function connected() {
console.log('connection succesful.');
// Fire the data_received event
eventEmitter.emit('data_received');
}
// Bind the connection event with the handler
eventEmitter.on('connection', connectHandler);
// Bind the data_received event with the anonymous function
eventEmitter.on('data_received', function() {
console.log('data received succesfully.');
});
// Fire the connection event
eventEmitter.emit('connection');
console.log("ProgramEnded.");
Output:
22
14. Write node js application that transfer a file as an attachment on web and 
enables browser to prompt the user to download file using express js.
Ans:
Main.js
var express = require('express'); 
var app = express(); 
var PORT = 3000;
window = {}; 
app.get('/',
function(req, res){
res.download('Hello.txt');
}); app.listen(PORT, function(err){
 if (err)
 console.log(err); 
console.log("Serverlistening on PORT", PORT);
});
Output:
23
15. write node js script to interact with the filesystem, and serve a web page from 
a file
Ans:
Read Files
demofile1.html
<html>
<body>
<h1>My Header</h1>
<p>My paragraph.</p>
</body>
</html>
demo_readfile.js
var http = require('http');
var fs = require('fs');
http.createServer(function (req, res) {
fs.readFile('demofile1.html', function(err, data) {
 res.writeHead(200, {'Content-Type': 'text/html'});
 res.write(data);
 return res.end();
});
}).listen(8081);
Output:
24
Create Files
var fs = require('fs');
fs.appendFile('mynewfile1.txt', 'Hello content!', function (err) {
 if (err) throw err;
console.log('Saved!');
});
Output:
Update Files
var fs = require('fs');
fs.appendFile('mynewfile1.txt', ' This is my text.', function (err) {
 if (err) throw err;
console.log('Updated!');
});
Output:
25
16. Install your Django app in which after running the server
Ans.
26
27
Output:
28
17. Create your Django app in which after running the server, you should see on 
the browser, the text “Hello! I am learning Django”, which you defined in the 
index view.
Ans.
my_tennis_club/my_tennis_club/urls.py
from django.contrib import admin
from django.urls import include, path
urlpatterns = [
 path('', include('members.urls')),
path('admin/', admin.site.urls),
]
Output:
29
18. Design a Django application that adds web pages with views and templates
Ans:
Views
my_tennis_club/members/views.py:
from django.shortcuts import render
from django.http import HttpResponse
def members(request):
 return HttpResponse("Hello world!")
Templates
my_tennis_club/members/templates/myfirst.html:
<!DOCTYPE html>
<html>
<body>
<h1>Hello World!</h1>
<p>Welcome to my first Django project!</p>
</body>
</html>
my_tennis_club/my_tennis_club/settings.py:
"""
Django settings for my_tennis_club project.
Generated by 'django-admin startproject' using Django 4.2.6.
For more information on this file, see
https://docs.djangoproject.com/en/4.2/topics/settings/
30
For the full list of settings and their values, see
https://docs.djangoproject.com/en/4.2/ref/settings/
"""
from pathlib import Path
# Build paths inside the project like this: BASE_DIR / 'subdir'.
BASE_DIR = Path(__file__).resolve().parent.parent
# Quick-start development settings - unsuitable for production
# See https://docs.djangoproject.com/en/4.2/howto/deployment/checklist/
# SECURITY WARNING: keep the secret key used in production secret!
SECRET_KEY = 'django-insecure-2p)3007l#7yaxp@9^-
epp59ik3%j0@@56(z&a(5zdrh)i6h$f3'
# SECURITY WARNING: don't run with debug turned on in production!
DEBUG = True
ALLOWED_HOSTS = []
# Application definition
INSTALLED_APPS = [
 'django.contrib.admin',
 'django.contrib.auth',
 'django.contrib.contenttypes',
 'django.contrib.sessions',
 'django.contrib.messages',
 'django.contrib.staticfiles',
 'members',
]
MIDDLEWARE = [
 'django.middleware.security.SecurityMiddleware',
 'django.contrib.sessions.middleware.SessionMiddleware',
 'django.middleware.common.CommonMiddleware',
 'django.middleware.csrf.CsrfViewMiddleware',
 'django.contrib.auth.middleware.AuthenticationMiddleware',
 'django.contrib.messages.middleware.MessageMiddleware',
 'django.middleware.clickjacking.XFrameOptionsMiddleware',
31
]
ROOT_URLCONF = 'my_tennis_club.urls'
TEMPLATES = [
 {
 'BACKEND': 'django.template.backends.django.DjangoTemplates',
 'DIRS': [],
 'APP_DIRS': True,
 'OPTIONS': {
 'context_processors': [
 'django.template.context_processors.debug',
 'django.template.context_processors.request',
 'django.contrib.auth.context_processors.auth',
 'django.contrib.messages.context_processors.messages',
 ],
 },
 },
]
WSGI_APPLICATION = 'my_tennis_club.wsgi.application'
# Database
# https://docs.djangoproject.com/en/4.2/ref/settings/#databases
DATABASES = {
 'default': {
 'ENGINE': 'django.db.backends.sqlite3',
 'NAME': BASE_DIR / 'db.sqlite3',
 }
}
# Password validation
# https://docs.djangoproject.com/en/4.2/ref/settings/#auth-password-validators
AUTH_PASSWORD_VALIDATORS = [
 {
 'NAME': 
'django.contrib.auth.password_validation.UserAttributeSimilarityValidator',
 },
 {
32
 'NAME': 'django.contrib.auth.password_validation.MinimumLengthValidator',
 },
 {
 'NAME': 'django.contrib.auth.password_validation.CommonPasswordValidator',
 },
 {
 'NAME': 'django.contrib.auth.password_validation.NumericPasswordValidator',
 },
]
# Internationalization
# https://docs.djangoproject.com/en/4.2/topics/i18n/
LANGUAGE_CODE = 'en-us'
TIME_ZONE = 'UTC'
USE_I18N = True
USE_TZ = True
# Static files (CSS, JavaScript, Images)
# https://docs.djangoproject.com/en/4.2/howto/static-files/
STATIC_URL = 'static/'
# Default primary key field type
# https://docs.djangoproject.com/en/4.2/ref/settings/#default-auto-field
DEFAULT_AUTO_FIELD = 'django.db.models.BigAutoField'
Output:
33<!--EndFragment-->
</body>
</html>