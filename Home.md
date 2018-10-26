ASP.NET MVC PROJECT
Name: SessionAuthMVC
Period: 2018/10/25 - 2018/11/02
Framework: 4.6.1
Template: MVC
Repository: johnparkgit (https://github.com/johnparkgit/SessionAuthMVC.git)

<package id="bootstrap" version="3.3.7" targetFramework="net461" />
<package id="jQuery" version="3.3.1" targetFramework="net461" />
<package id="Microsoft.AspNet.Mvc" version="5.2.4" targetFramework="net461" />
<package id="Microsoft.AspNet.Razor" version="3.2.4" targetFramework="net461" />
<package id="EntityFramework" version="6.2.0" targetFramework="net461" />
Installed Packages
1. Entity Framework
 
Description: Implement customer authentication using session. Implement some features from .net Identity such as email confirm.
2. Session authentication (Authorize filter)
3. Login
	a. Lockout
4. User Register
	a. Confirm email
	b. Encrypt password
5. Reset Password (email)
6. Forgot Password (email)
Controller
1. AccountController
	a. Login    
	b. Register
Models
1. Users
2. UserModel
3. UserListModel
Service
View
Filter
	1. UserAuthenticationFilter
Common
Service
Context
1. AuthContext
Error handling 
	a. Server side exception (controller, service)
	b. Global exception (global.asax)
Dependency injection
	c. Autofac
	d. MS Extension
7. Controller & Service (no repository) – service uses interface
Automapper –
1. use custom mapper like rogers project
 
Entity Framework
	Install EF using NuGet
Database
Tables
· Users
create table Users(
	ID            int identity(1,1),
	UserID            nvarchar(50),
	PasswordHash        nvarchar(500),
	Email            nvarchar(500),
	DateCreated        datetime,
	DateModified        datetime,
	LastName        nvarchar(500),
	FirstName        nvarchar(500),
	EmailConfirmed    bit,
	SecurityStamp        nvarchar(500),
	UserStatus        int,
	AccessFailedCount    int,
	Deleted        bit

)
)