
<!DOCTYPE html>
<html lang="en" data-ng-app="myApp">
<head>
    <meta charset="UTF-8">
    <title>Assingment</title>
</head>
<link href="bootStrap.css">
<script src="//ajax.googleapis.com/ajax/libs/angularjs/1.2.1/angular.min.js"></script>
<script src="//ajax.googleapis.com/ajax/libs/angularjs/1.2.1/angular-route.min.js"></script>
<script src="script1.js"></script>

<body>
<h3> User Details</h3>

<p data-ng-repeat=" details in detail"></p>
{{info.data}}
<div data-ng-controller="cntrl">
    <div data-ng-repeat="details in detail">
        <p>{{details.name}}</p>
    </div>
<p> {{error}}</p>
    {{detail}}
<div  class="modal-body">
    <div data-ng-repeat="users in user"| >
    <form class="form-group" name="contact">
      <h4>  User Name:<strong><i>{{users.login}}</i></strong></h4>
      Id Number:<input type="text" data-ng-model="users.id" class="input-xlarge"><br>
        <br>
        User Email:
       <input type="email" data-ng-model="user.login" class="input-xlarge"><br>
        <br>
        Followers:   {{users.followers}}
        <a href="">{{users.html_url}}</a>
        </div>
    </form>

</div>
    </div>
</body>
</html>